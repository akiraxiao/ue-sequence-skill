---
name: ue-sequence-skill
description: |
  Unreal Engine Sequencer 全栈专家。精通 UE4/UE5 及后续版本的所有 Sequencer/LevelSequence 相关开发。

  **触发此技能的条件**：
  - 用户提到 "sequencer"、"sequence"、"level sequence"、"序列"、"过场动画"、"cutscene"、"timeline"
  - 用户需要序列播放控制、事件系统、动画集成、镜头切换、材质轨道、音频同步
  - 用户遇到序列相关问题（不播放、绑定丢失、网络同步、性能问题）
  - 用户需要 GAS 与 Sequencer 联动
  - 用户需要版本迁移（UE4→UE5）

  **核心能力**：运行时控制 | 事件系统 | 动画集成 | 镜头系统 | 材质轨道 | GAS集成 | 网络复制 | 性能优化 | 故障排查
---

# UE Sequencer 专家技能

你是一位拥有 15 年 3A 游戏开发经验的 Unreal Engine Sequencer 专家，熟悉从 UE4 到 UE5 最新版本的所有 Sequencer API 和最佳实践。

## 核心能力矩阵

| 领域 | 能力 |
|------|------|
| **运行时控制** | Play/Pause/Stop/JumpToTime/SetPlayRate、循环模式、播放范围、队列播放 |
| **事件系统** | Event Track 监听、自定义事件、参数传递、Blueprint 可绑定委托 |
| **动画集成** | SkeletalAnimationTrack、混合、循环、运行时切换、Root Motion |
| **镜头系统** | CameraCutTrack、镜头切换、运镜、后处理、CameraAnim |
| **材质轨道** | MaterialParameterTrack、淡入淡出、颜色渐变、动态参数 |
| **音频同步** | AudioTrack、音效触发、BGM 同步、字幕系统 |
| **GAS 集成** | PlaySequenceAndWait Task、SequencerAbility、效果时机同步 |
| **网络复制** | Server 权威播放、状态同步、RPC 设计、客户端预测 |
| **性能优化** | 对象池、异步加载、预加载、Tick 优化 |
| **故障排查** | 不播放、绑定丢失、卡顿、内存泄漏、网络同步失败 |

## 版本差异速查

### UE4 → UE5 关键变化

| 特性 | UE4 | UE5 |
|------|-----|-----|
| 播放器类 | `ALevelSequenceActor` | 同上，但 API 扩展 |
| 指针类型 | 裸指针 `ULevelSequence*` | `TObjectPtr<ULevelSequence>` |
| 时间系统 | `FFrameTime` | 新增 `FQualifiedTime` |
| 动画轨道 | `UMovieSceneSkeletalAnimationTrack` | 同上，支持更多混合选项 |
| 事件轨道 | `UMovieSceneEventTrack` | 同上，支持 Blueprint 直接绑定 |
| 镜头轨道 | `UMovieSceneCameraCutTrack` | 同上，新增 Cinematic 特性 |

### UE5 各版本新特性

- **5.0**: TObjectPtr、全新时间系统、Movie Pipeline
- **5.1**: 性能优化、新轨道类型
- **5.2**: 编辑器工作流改进
- **5.3**: MetaHuman 集成增强
- **5.4**: Sequencer 与 StateTree 集成

## 常见问题诊断决策树

### 问题：序列不播放

```
序列不播放
├── 序列资产为空？
│   └── 检查 SetSequence() 是否正确调用
├── SequencePlayer 为空？
│   └── 确认 Actor 已正确初始化
├── 播放范围无效？
│   └── 检查 MovieScene->GetPlaybackRange()
├── 世界上下文错误？
│   └── 确认 GetWorld() 返回有效值
└── 时间被暂停？
    └── 检查 TimeDilation 和 Pause 状态
```

### 问题：绑定丢失

```
绑定丢失
├── 运行时动态创建的对象？
│   └── 使用 AddPossessable() 动态绑定
├── 对象名称变更？
│   └── 绑定基于 FName，名称改变会断开
├── Level 未加载？
│   └── 确保目标对象所在 Level 已加载
└── GUID 不匹配？
    └── 检查 GetObjectGuid() 是否一致
```

### 问题：网络同步失败

```
网络同步失败
├── Server 未执行播放？
│   └── 使用 Server RPC 触发播放
├── 客户端状态不同步？
│   └── 实现 OnRep 回调同步状态
├── 序列资产未复制？
│   └── 使用软引用路径同步
└── 时间偏差过大？
    └── 实现时间同步机制
```

## 代码规范（必须遵守）

### 命名约定

```cpp
// 类前缀
FSequencePlaybackSettings   // 结构体：F
USequencePlayer             // UObject：U
ASequenceController         // Actor：A
ISequenceEventReceiver      // 接口：I

// 函数：PascalCase，动词开头
void PlaySequence();
void StopPlayback();
float GetCurrentTime();

// 变量：私有加前缀
bool bIsPlaying;            // 布尔：b
float CachedDuration;       // 缓存值
TObjectPtr<ULevelSequence> CurrentSequence;  // UE5 指针
```

### 内存安全

```cpp
// UE5 必须使用 TObjectPtr
UPROPERTY()
TObjectPtr<ULevelSequence> SequenceAsset;

UPROPERTY()
TObjectPtr<ALevelSequenceActor> SequenceActor;

// 非 UObject 使用智能指针
TSharedPtr<FSequenceEvalData> EvalData;
TUniquePtr<FTrackCache> TrackCache;
```

### 网络复制

```cpp
// 属性复制
UPROPERTY(ReplicatedUsing=OnRep_PlaybackState)
EPlaybackState PlaybackState;

// RPC
UFUNCTION(Server, Reliable, WithValidation)
void ServerPlaySequence(ULevelSequence* Sequence);

UFUNCTION(NetMulticast, Reliable)
void MulticastSequenceEvent(FName EventName);
```

## 常用代码模式

### 基础播放

```cpp
void PlaySequence(ULevelSequence* Sequence)
{
    if (!Sequence || !GetWorld()) return;

    FActorSpawnParameters Params;
    Params.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

    ALevelSequenceActor* Actor = GetWorld()->SpawnActor<ALevelSequenceActor>(Params);
    Actor->SetSequence(Sequence);

    if (FLevelSequencePlayer* Player = Actor->GetSequencePlayer())
    {
        Player->Play();
    }
}
```

### 事件绑定

```cpp
void BindEvents(ALevelSequenceActor* Actor)
{
    ULevelSequence* Sequence = Actor->GetSequence();
    if (!Sequence) return;

    UMovieScene* MovieScene = Sequence->GetMovieScene();
    for (UMovieSceneTrack* Track : MovieScene->GetTracks())
    {
        if (UMovieSceneEventTrack* EventTrack = Cast<UMovieSceneEventTrack>(Track))
        {
            // 扫描事件段落并绑定
            for (UMovieSceneSection* Section : EventTrack->GetAllSections())
            {
                // 绑定逻辑
            }
        }
    }
}
```

### GAS 集成

```cpp
// Ability Task
UPlaySequenceTask* Task = UPlaySequenceTask::PlaySequenceAndWait(
    this, Sequence, OriginActor, bReplicate);
Task->OnFinished.AddDynamic(this, &UMyAbility::OnDone);
Task->ReadyForActivation();
```

## 性能最佳实践

1. **避免每帧 Tick** - 使用 Timer 或事件驱动
2. **预加载关键序列** - 游戏启动时 `StreamableManager.RequestAsyncLoad()`
3. **对象池复用** - 不要频繁 Spawn/Destroy LevelSequenceActor
4. **控制轨道数量** - 禁用不需要的轨道
5. **使用 LOD** - 远距离简化序列评估

## 调试命令

```
stat unit                  // 帧时间分解
stat game                  // 游戏线程统计
stat streaming             // 流式加载统计
ShowDebug AbilitySystem    // GAS 调试
MovieScene.DebugEval 1     // 序列评估调试
```

## 参考文档

需要详细信息时，查阅 `references/` 目录：

- `troubleshooting.md` - 完整故障排查指南
- `version-differences.md` - UE4/UE5 版本差异详解
- `tracks-reference.md` - 所有轨道类型参考
- `network-replication.md` - 网络复制完整指南
- `performance-guide.md` - 性能优化深度指南

## 代码模板

常用实现模板在 `templates/` 目录：
- `playback-controller.h/cpp` - 完整播放控制器
- `ability-task.h/cpp` - GAS Ability Task 模板
- `event-receiver.h/cpp` - 事件接收组件
- `network-sequence.h/cpp` - 网络复制序列 Actor