# Sequencer 故障排查完整指南

## 目录

1. [播放问题](#播放问题)
2. [绑定问题](#绑定问题)
3. [动画问题](#动画问题)
4. [事件问题](#事件问题)
5. [网络问题](#网络问题)
6. [性能问题](#性能问题)
7. [内存问题](#内存问题)

---

## 播放问题

### 问题：序列完全不播放

**症状**：调用 Play() 后没有任何反应

**排查步骤**：

```cpp
// 1. 检查序列资产
if (!Sequence)
{
    UE_LOG(LogTemp, Error, TEXT("Sequence is null"));
    return;
}

// 2. 检查 World 上下文
if (!GetWorld())
{
    UE_LOG(LogTemp, Error, TEXT("World is null"));
    return;
}

// 3. 检查播放器
FLevelSequencePlayer* Player = SequenceActor->GetSequencePlayer();
if (!Player)
{
    UE_LOG(LogTemp, Error, TEXT("Player is null"));
    return;
}

// 4. 检查播放范围
ULevelSequence* Seq = SequenceActor->GetSequence();
if (Seq && Seq->GetMovieScene())
{
    TRange<FFrameNumber> Range = Seq->GetMovieScene()->GetPlaybackRange();
    if (Range.IsEmpty())
    {
        UE_LOG(LogTemp, Warning, TEXT("Playback range is empty"));
    }
}
```

**常见原因**：
| 原因 | 解决方案 |
|------|----------|
| 序列资产未设置 | 调用 `SetSequence()` |
| World 未初始化 | 确保在 BeginPlay 后调用 |
| 播放范围无效 | 检查 MovieScene 设置 |
| 组件未注册 | 调用 `RegisterComponent()` |

### 问题：序列播放后立即停止

**症状**：Play() 调用后序列只播放一帧就停止

**原因分析**：
1. 播放范围只有一帧
2. 播放速率被设置为 0
3. 序列已标记为完成

**解决方案**：

```cpp
// 检查播放速率
if (Player->GetPlaybackRate() <= 0.0f)
{
    Player->SetPlaybackRate(1.0f);
}

// 检查播放状态
if (Player->IsFinished())
{
    Player->SetPlaybackPosition(0.0f);
    Player->Play();
}
```

### 问题：序列播放速度异常

**症状**：播放太快或太慢

**排查**：

```cpp
// 检查播放速率
float Rate = Player->GetPlaybackRate();

// 检查时间稀释
float TimeDilation = GetWorld()->GetTimeSeconds() / GetWorld()->GetUnpausedTimeSeconds();

// 检查帧率设置
UMovieScene* MovieScene = Sequence->GetMovieScene();
FFrameRate DisplayRate = MovieScene->GetDisplayRate();
FFrameRate TickResolution = MovieScene->GetTickResolution();
```

---

## 绑定问题

### 问题：运行时绑定丢失

**症状**：序列中的对象在运行时未正确绑定

**原因分析**：

1. **对象名称不匹配**
```cpp
// 绑定基于 FName，如果对象名称改变，绑定会断开
// 检查绑定名称
for (const FMovieSceneBinding& Binding : MovieScene->GetBindings())
{
    FName BindingName = Binding.GetName();
    UE_LOG(LogTemp, Log, TEXT("Binding: %s"), *BindingName.ToString());
}
```

2. **对象未在场景中**
```cpp
// 动态创建的对象需要手动绑定
FGuid BindingGuid = MovieScene->AddPossessable(ObjectName, ObjectClass);
```

3. **Level 未加载**
```cpp
// 确保目标对象所在 Level 已加载
if (!Object->GetLevel()->IsLoaded())
{
    UE_LOG(LogTemp, Warning, TEXT("Level not loaded"));
}
```

### 问题：动态创建的对象无法绑定

**解决方案**：

```cpp
// 方法1：使用 AddPossessable
FGuid BindingGuid = MovieScene->AddPossessable(
    NewActor->GetFName(),
    NewActor->GetClass()
);

// 方法2：使用 BindingReferences
FMovieSceneObjectBindingID BindingID;
BindingID.Guid = BindingGuid;
SequenceActor->BindingReferences.Add(BindingID, NewActor);
```

---

## 动画问题

### 问题：动画不播放或播放错误

**排查步骤**：

```cpp
// 1. 检查动画轨道
UMovieSceneSkeletalAnimationTrack* AnimTrack = ...;
if (!AnimTrack)
{
    UE_LOG(LogTemp, Error, TEXT("Animation track not found"));
}

// 2. 检查动画段落
TArray<UMovieSceneSection*> Sections = AnimTrack->GetAllSections();
for (UMovieSceneSection* Section : Sections)
{
    if (!Section->IsActive())
    {
        UE_LOG(LogTemp, Warning, TEXT("Section is inactive"));
    }
}

// 3. 检查动画资产
UMovieSceneSkeletalAnimationSection* AnimSection = Cast<UMovieSceneSkeletalAnimationSection>(Section);
if (AnimSection)
{
    UAnimSequenceBase* Anim = AnimSection->GetAnimSequence();
    if (!Anim)
    {
        UE_LOG(LogTemp, Error, TEXT("Animation asset is null"));
    }
}
```

### 问题：动画混合异常

**症状**：动画切换时有跳变或抖动

**解决方案**：

```cpp
// 设置混合时间
AnimSection->SetEaseInDuration(FFrameNumber(10));  // 10帧淡入
AnimSection->SetEaseOutDuration(FFrameNumber(10)); // 10帧淡出

// 或使用秒
float BlendTime = 0.25f;
FFrameRate Resolution = MovieScene->GetTickResolution();
FFrameNumber BlendFrames = Resolution.AsFrameNumber(BlendTime);
```

### 问题：Root Motion 不生效

**原因**：序列默认不启用 Root Motion

**解决方案**：

```cpp
// 在序列设置中启用 Root Motion
// 或在动画段落中设置
AnimSection->SetEnableRootMotionTranslation(true);
```

---

## 事件问题

### 问题：Event Track 事件未触发

**排查步骤**：

```cpp
// 1. 检查事件轨道是否存在
bool bHasEventTrack = false;
for (UMovieSceneTrack* Track : MovieScene->GetTracks())
{
    if (Cast<UMovieSceneEventTrack>(Track))
    {
        bHasEventTrack = true;
        break;
    }
}

// 2. 检查事件段落
for (UMovieSceneSection* Section : EventTrack->GetAllSections())
{
    if (UMovieSceneEventSection* EventSection = Cast<UMovieSceneEventSection>(Section))
    {
        // 检查事件定义
        TRange<FFrameNumber> Range = EventSection->GetRange();
        UE_LOG(LogTemp, Log, TEXT("Event range: %d - %d"),
            Range.GetLowerBoundValue().Value,
            Range.GetUpperBoundValue().Value);
    }
}

// 3. 检查事件接收器绑定
// 确保实现了正确的接口或委托绑定
```

### 问题：事件参数无法传递

**解决方案**：

```cpp
// 使用结构化事件数据
USTRUCT()
struct FSequenceEventData
{
    GENERATED_BODY()

    UPROPERTY()
    FName EventName;

    UPROPERTY()
    TMap<FName, FString> Parameters;
};

// 在触发时传递参数
FSequenceEventData EventData;
EventData.EventName = EventName;
EventData.Parameters.Add(TEXT("Damage"), FString::FromInt(100));
OnSequenceEvent.Broadcast(EventData);
```

---

## 网络问题

### 问题：客户端看不到序列播放

**原因分析**：
1. Server 未正确执行播放
2. 状态未复制到客户端
3. 序列资产路径不同步

**解决方案**：

```cpp
// 1. Server RPC 触发播放
UFUNCTION(Server, Reliable, WithValidation)
void ServerPlaySequence(ULevelSequence* Sequence);

void AMyActor::ServerPlaySequence_Implementation(ULevelSequence* Sequence)
{
    PlaySequenceInternal(Sequence);
    // 复制到客户端
    CurrentSequencePath = Sequence->GetPathName();
    ClientSyncSequence(CurrentSequencePath);
}

// 2. 客户端同步
UFUNCTION(Client, Reliable)
void ClientSyncSequence(const FString& SequencePath);

void AMyActor::ClientSyncSequence_Implementation(const FString& SequencePath)
{
    ULevelSequence* Sequence = LoadObject<ULevelSequence>(nullptr, *SequencePath);
    if (Sequence)
    {
        PlaySequenceInternal(Sequence);
    }
}

// 3. 状态复制
UPROPERTY(ReplicatedUsing=OnRep_PlaybackState)
EPlaybackState PlaybackState;

void AMyActor::OnRep_PlaybackState()
{
    // 客户端响应状态变化
    switch (PlaybackState)
    {
        case EPlaybackState::Playing:
            // 同步播放
            break;
        case EPlaybackState::Paused:
            // 同步暂停
            break;
    }
}
```

### 问题：时间不同步

**解决方案**：

```cpp
// 定期同步时间
UFUNCTION(NetMulticast, Unreliable)
void MulticastSyncTime(float ServerTime, float SequenceTime);

void AMyActor::MulticastSyncTime_Implementation(float ServerTime, float SequenceTime)
{
    float LocalTime = GetWorld()->GetTimeSeconds();
    float Latency = LocalTime - ServerTime;

    // 补偿延迟
    float TargetTime = SequenceTime + Latency * 0.5f;
    Player->SetPlaybackPosition(TargetTime);
}
```

---

## 性能问题

### 问题：序列播放卡顿

**诊断**：

```
// 控制台命令
stat unit
stat game
stat streaming

// 分析结果
// Game 线程高：评估开销大
// GPU 高：渲染开销大
// Streaming 高：资源加载瓶颈
```

**优化方案**：

1. **减少轨道数量**
```cpp
// 禁用不需要的轨道
for (UMovieSceneTrack* Track : MovieScene->GetTracks())
{
    if (!IsTrackNeeded(Track))
    {
        Track->SetEnabled(false);
    }
}
```

2. **预加载资源**
```cpp
// 游戏启动时预加载
TArray<FSoftObjectPath> PathsToLoad;
for (ULevelSequence* Seq : CriticalSequences)
{
    PathsToLoad.Add(FSoftObjectPath(Seq->GetPathName()));
}

FStreamableManager& Manager = UAssetManager::GetStreamableManager();
Manager.RequestAsyncLoad(PathsToLoad);
```

3. **使用对象池**
```cpp
// 复用 LevelSequenceActor
TArray<ALevelSequenceActor*> ActorPool;

ALevelSequenceActor* AcquireFromPool()
{
    for (ALevelSequenceActor* Actor : ActorPool)
    {
        if (!Actor->GetSequencePlayer()->IsPlaying())
        {
            return Actor;
        }
    }
    // 池满，创建新的
    return GetWorld()->SpawnActor<ALevelSequenceActor>();
}

void ReturnToPool(ALevelSequenceActor* Actor)
{
    Actor->GetSequencePlayer()->Stop();
    Actor->SetSequence(nullptr);
}
```

---

## 内存问题

### 问题：内存持续增长

**诊断**：

```cpp
// 检查序列引用
TArray<UObject*> ReferencedObjects;
GetObjectsWithOuter(Sequence, ReferencedObjects);
UE_LOG(LogTemp, Log, TEXT("Referenced objects: %d"), ReferencedObjects.Num());

// 检查绑定
int32 BindingCount = MovieScene->GetBindings().Num();
UE_LOG(LogTemp, Log, TEXT("Binding count: %d"), BindingCount);
```

**解决方案**：

```cpp
// 1. 及时销毁序列 Actor
if (SequenceActor)
{
    SequenceActor->Destroy();
    SequenceActor = nullptr;
}

// 2. 清除序列引用
CurrentSequence = nullptr;

// 3. 强制垃圾回收（谨慎使用）
GEngine->ForceGarbageCollection(true);
```

### 问题：序列资源未释放

**解决方案**：

```cpp
// 使用软引用
UPROPERTY()
TSoftObjectPtr<ULevelSequence> SequenceRef;

// 异步加载和卸载
void LoadAndPlay()
{
    FStreamableManager& Manager = UAssetManager::GetStreamableManager();
    Manager.RequestAsyncLoad(
        SequenceRef.ToSoftObjectPath(),
        FStreamableDelegate::CreateLambda([this]() {
            PlaySequence(SequenceRef.Get());
        })
    );
}

void UnloadWhenDone()
{
    if (SequenceRef.IsValid())
    {
        SequenceRef.Reset();
    }
}
```