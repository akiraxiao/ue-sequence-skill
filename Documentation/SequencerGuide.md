# UE5 Sequencer 完整开发指南

## 目录
1. [核心架构](#核心架构)
2. [运行时控制](#运行时控制)
3. [动画集成](#动画集成)
4. [事件轨道](#事件轨道)
5. [播放控制器](#播放控制器)
6. [GAS集成](#gas集成)

---

## 核心架构

### 1. Level Sequence Actor

Level Sequence Actor 是在关卡中播放序列的核心组件。

```
关卡中:
┌─────────────────────────────────────┐
│  Level Sequence Actor               │
│  ├── Level Sequence Asset          │
│  ├── Playback Settings             │
│  ├── Binding References            │
│  └── Tracks                        │
│      ├── Camera Track              │
│      ├── Animation Track           │
│      ├── Event Track               │
│      ├── Transform Track           │
│      └── ...                       │
└─────────────────────────────────────┘
```

### 2. 核心类继承关系

```
UObject
├── UMovieSceneSequence (抽象)
│   └── ULevelSequence
│
├── UMovieScene (序列数据容器)
│   ├── Tracks Array
│   ├── PlaybackRange
│   └── DisplayRate
│
├── UMovieSceneTrack (轨道基类)
│   ├── UMovieSceneCameraCutTrack
│   ├── UMovieScene3DTransformTrack
│   ├── UMovieSceneSkeletalAnimationTrack
│   ├── UMovieSceneEventTrack
│   └── ...
│
└── AActor
    └── ALevelSequenceActor
        ├── Sequence Player
        └── Camera Component
```

### 3. 关键概念

| 概念 | 说明 |
|------|------|
| **Level Sequence** | 关卡序列资产，存储所有动画数据 |
| **Master Sequence** | 主序列，可包含多个镜头序列 |
| **Shot Track** | 镜头轨道，管理多个镜头切换 |
| **Binding** | 绑定，将轨道数据映射到Actor |
| **Track** | 轨道，存储特定类型的关键帧 |
| **Section** | 段落，轨道中的时间段落 |
| **Key** | 关键帧，存储具体数值 |

### 4. 时间系统

```cpp
// 时间单位
FFrameTime     // 精确时间（帧 + 子帧）
FFrameNumber   // 整数帧号
FQualifiedTime // 带帧率的时间

// 时间转换
FFrameNumber Frame = Time.ConvertTo(FrameRate);
float Seconds = Time / FrameRate;
```

---

## 运行时控制

### 1. C++ 基础控制

```cpp
// 播放序列
void AMyActor::PlaySequence(ULevelSequence* Sequence)
{
    if (Sequence)
    {
        // 创建序列Actor
        FActorSpawnParameters SpawnParams;
        ALevelSequenceActor* SequenceActor = GetWorld()->SpawnActor<ALevelSequenceActor>(SpawnParams);

        // 设置序列资产
        SequenceActor->SetSequence(Sequence);

        // 获取播放器
        FLevelSequencePlayer* Player = SequenceActor->GetSequencePlayer();

        // 开始播放
        if (Player)
        {
            Player->Play();
        }
    }
}
```

### 2. Blueprint 函数库

```cpp
// UMySequencerLibrary.h
UCLASS()
class UMySequencerLibrary : public UBlueprintFunctionLibrary
{
    GENERATED_BODY()

public:
    // 播放序列
    UFUNCTION(BlueprintCallable, Category = "Sequencer")
    static void PlayLevelSequence(ALevelSequenceActor* SequenceActor);

    // 暂停序列
    UFUNCTION(BlueprintCallable, Category = "Sequencer")
    static void PauseLevelSequence(ALevelSequenceActor* SequenceActor);

    // 跳转到时间
    UFUNCTION(BlueprintCallable, Category = "Sequencer")
    static void JumpToTime(ALevelSequenceActor* SequenceActor, float TimeInSeconds);

    // 设置播放速度
    UFUNCTION(BlueprintCallable, Category = "Sequencer")
    static void SetPlaybackRate(ALevelSequenceActor* SequenceActor, float Rate);

    // 获取当前时间
    UFUNCTION(BlueprintPure, Category = "Sequencer")
    static float GetCurrentTime(ALevelSequenceActor* SequenceActor);

    // 获取总时长
    UFUNCTION(BlueprintPure, Category = "Sequencer")
    static float GetTotalDuration(ALevelSequenceActor* SequenceActor);

    // 检查是否正在播放
    UFUNCTION(BlueprintPure, Category = "Sequencer")
    static bool IsPlaying(ALevelSequenceActor* SequenceActor);
};
```

---

## 动画集成

### 1. Skeletal Mesh 动画轨道

```cpp
// 在运行时添加动画轨道
void AddAnimationTrack(ULevelSequence* Sequence, USkeletalMeshComponent* SkelMesh)
{
    UMovieScene* MovieScene = Sequence->GetMovieScene();

    // 创建绑定
    FGuid BindingGuid = MovieScene->AddPossessable(SkelMesh->GetFName(), SkelMesh->GetClass());

    // 添加动画轨道
    UMovieSceneSkeletalAnimationTrack* AnimTrack =
        MovieScene->AddTrack<UMovieSceneSkeletalAnimationTrack>(BindingGuid);

    // 创建动画段落
    UMovieSceneSkeletalAnimationSection* AnimSection =
        Cast<UMovieSceneSkeletalAnimationSection>(AnimTrack->AddSection(0, 100));

    // 设置动画资产
    AnimSection->SetAnimSequence(AnimationAsset);
}
```

### 2. 混合动画

```cpp
// 动画混合设置
void SetupAnimationBlending(UMovieSceneSkeletalAnimationSection* Section)
{
    // 设置混合参数
    Section->SetStartTime(0);
    Section->SetEndTime(100);

    // 淡入淡出
    Section->SetEaseIn(5);   // 5帧淡入
    Section->SetEaseOut(5);  // 5帧淡出
}
```

---

## 事件轨道

### 1. 创建事件轨道

```cpp
// 添加事件轨道
UMovieSceneEventTrack* AddEventTrack(ULevelSequence* Sequence)
{
    UMovieScene* MovieScene = Sequence->GetMovieScene();

    // 创建事件轨道
    UMovieSceneEventTrack* EventTrack =
        MovieScene->AddTrack<UMovieSceneEventTrack>();

    return EventTrack;
}

// 添加事件关键帧
void AddEventKey(UMovieSceneEventTrack* EventTrack, FFrameNumber Time, FName EventName)
{
    // 创建事件段落
    UMovieSceneEventSection* EventSection =
        Cast<UMovieSceneEventSection>(EventTrack->CreateNewSection());

    EventTrack->AddSection(*EventSection);

    // 设置事件
    EventSection->SetEventName(Time, EventName);
}
```

### 2. 事件委托系统

```cpp
// 事件接收器组件
UCLASS()
class USequenceEventReceiver : public UActorComponent
{
    GENERATED_BODY()

public:
    // 绑定事件
    UFUNCTION(BlueprintCallable, Category = "Sequencer Events")
    void BindToSequenceEvents(ALevelSequenceActor* SequenceActor);

    // 事件回调
    UFUNCTION()
    void OnSequenceEvent(FName EventName);

private:
    UPROPERTY()
    ALevelSequenceActor* BoundSequenceActor;
};
```

---

## 播放控制器

### 1. 完整播放控制器

```cpp
// ASequencerPlaybackController.h
UCLASS()
class ASequencerPlaybackController : public AActor
{
    GENERATED_BODY()

public:
    ASequencerPlaybackController();

    // 播放控制
    UFUNCTION(BlueprintCallable, Category = "Playback")
    void Play();

    UFUNCTION(BlueprintCallable, Category = "Playback")
    void Pause();

    UFUNCTION(BlueprintCallable, Category = "Playback")
    void Stop();

    UFUNCTION(BlueprintCallable, Category = "Playback")
    void SkipToTime(float TimeInSeconds);

    UFUNCTION(BlueprintCallable, Category = "Playback")
    void SetPlayRate(float Rate);

    // 循环控制
    UFUNCTION(BlueprintCallable, Category = "Playback")
    void SetLooping(bool bLoop);

    // 播放范围
    UFUNCTION(BlueprintCallable, Category = "Playback")
    void SetPlaybackRange(float StartTime, float EndTime);

    // 事件
    UPROPERTY(BlueprintAssignable, Category = "Playback Events")
    FOnPlaybackFinished OnPlaybackFinished;

    UPROPERTY(BlueprintAssignable, Category = "Playback Events")
    FOnPlaybackPaused OnPlaybackPaused;

    UPROPERTY(BlueprintAssignable, Category = "Playback Events")
    FOnTimeChanged OnTimeChanged;

protected:
    virtual void Tick(float DeltaTime) override;

    UPROPERTY(EditAnywhere, Category = "Sequencer")
    ALevelSequenceActor* TargetSequenceActor;

    UPROPERTY(EditAnywhere, Category = "Sequencer")
    TArray<ALevelSequenceActor*> QueueSequences;

private:
    bool bIsPlaying;
    float CurrentPlayRate;
    bool bIsLooping;
};
```

---

## GAS集成

### 1. Ability 与 Sequencer 联动

```cpp
// USequencerAbility.h
UCLASS()
class USequencerAbility : public UGameplayAbility
{
    GENERATED_BODY()

public:
    virtual void ActivateAbility(...) override;

    UFUNCTION()
    void OnSequenceFinished();

    UFUNCTION()
    void OnSequenceEvent(FName EventName);

protected:
    UPROPERTY(EditAnywhere, Category = "Sequencer")
    ULevelSequence* SequenceToPlay;

    UPROPERTY(EditAnywhere, Category = "Sequencer")
    bool bWaitForSequenceEnd = true;

    UPROPERTY(EditAnywhere, Category = "Sequencer")
    TArray<FName> TriggerEventNames;

private:
    UPROPERTY()
    ALevelSequenceActor* SpawnedSequenceActor;
};
```

### 2. Gameplay Task 集成

```cpp
// UPlaySequenceTask.h
UCLASS()
class UPlaySequenceTask : public UAbilityTask
{
    GENERATED_BODY()

public:
    // 创建任务
    UFUNCTION(BlueprintCallable, Category = "Ability|Tasks",
        meta = (HidePin = "OwningAbility", DefaultToSelf = "OwningAbility"))
    static UPlaySequenceTask* PlaySequenceAndWait(
        UGameplayAbility* OwningAbility,
        ULevelSequence* Sequence,
        AActor* OwnerActor,
        bool bReplicate = true);

    // 完成
    UPROPERTY(BlueprintAssignable)
    FGenericTaskDelegate OnFinished;

    // 事件
    UPROPERTY(BlueprintAssignable)
    FSequenceEventDelegate OnSequenceEvent;

protected:
    virtual void Activate() override;
    void OnSequenceFinished();
    void OnSequenceEvent(FName EventName);

private:
    UPROPERTY()
    ULevelSequence* SequenceAsset;

    UPROPERTY()
    AActor* TargetActor;

    bool bReplicate;
};
```

---

## 最佳实践

### 性能优化

1. **预加载序列资产**
```cpp
// 在游戏启动时预加载
void PreloadSequences()
{
    for (ULevelSequence* Seq : CriticalSequences)
    {
        Seq->ConditionalPostLoad();
    }
}
```

2. **使用模板Actor**
```cpp
// 复用序列Actor避免频繁Spawn/Destroy
void RecycleSequenceActor(ALevelSequenceActor* Actor)
{
    Actor->GetSequencePlayer()->Stop();
    Actor->SetSequence(nullptr);
    // 放回对象池
}
```

3. **异步加载大型序列**
```cpp
// Streamable Manager 异步加载
void LoadSequenceAsync(FSoftObjectPath SequencePath, FOnSequenceLoaded Callback)
{
    StreamableManager.RequestAsyncLoad(
        SequencePath,
        FStreamableDelegate::CreateLambda([Callback, SequencePath]() {
            Callback.ExecuteIfBound(Cast<ULevelSequence>(SequencePath.ResolveObject()));
        })
    );
}
```

### 网络复制

```cpp
// 复制序列状态
void GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const override
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(AMySequencerActor, bIsPlaying);
    DOREPLIFETIME(AMySequencerActor, CurrentTime);
    DOREPLIFETIME(AMySequencerActor, PlayRate);
}
```