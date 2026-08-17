# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

qingdan run 再也回不来了：命令行上一行都不印，直接 fatal error: all goroutines are asleep - deadlock!，退出码 2；容器里 docker run <image> run 同样。帮我定位根因。

流水线九步分六个阶段，其中第 4 阶段是四条策略规则同时跑，跑完把四份结果收回来。现在的表现：

1. 只要运行走到第 4 阶段就死住：main 与 clean 两份目录都一样；
2. 死住时 Go 运行时判的是 all goroutines are asleep - deadlock!，栈上第一条是 goroutine 1 [semacquire]；
3. 一件活也没有的时候完全正常，立刻交回空；
4. 一件活的时候也死住——这条最奇怪：只有一件活，也回不来；
5. 活的件数从 1 试到 13，每一个都死住；
6. 每件活自己的逻辑没问题：单独调四条规则中的任何一条都对，四条规则各自的包全绿；
7. 在已有的结果上做的那些纯计算全对：挑第一处失败、数失败几份、列出干净那几份说的话、判断一份是否干净，全部照旧；
8. qingdan run -budget 3 仍以 7 退出（预算在第 3 步就用尽，走不到第 4 阶段），qingdan run -tries 1 仍以 6 退出（第 1 步就失败），qingdan plan / plan -publish 一字不差；
9. 只读的板全部正常：overview / components / advisories / versions / findings / waivers / policy / steps / catalogues / codes 一字不差；
10. 命令行上 40 条调用里 8 条不同，全部是 run 那一族，其余 32 条一字不差；
11. go vet 一声不响；go build 也一声不响。

复现：让流水线跑到第 4 阶段——qingdan run 即可；或者直接把一件活交给并行那一层。

请给出根因：说清为什么一件活也没有时正常、为什么只有一件活时也死住、为什么每件活自己的逻辑都对、为什么在已有结果上做的纯计算全对、为什么 run -budget 3 与 run -tries 1 反而正常、为什么只读的板一个都没受影响、为什么 Go 运行时能判成死锁而不是一直挂着、为什么 go vet 一声不响，并指出具体是哪个文件、哪个函数、哪一行造成的。

不要改目标仓库的任何文件，只要定位与说明。

## 含 Bug 版本

- 仓库：vance1028/qingdan-03
- 仓库地址：https://github.com/vance1028/qingdan-03.git
- parent SHA：64585e4d7f824d6bd2b7cf514a44fd5b18c70079

## 复现步骤

```bash
git clone -- https://github.com/vance1028/qingdan-03.git bug-repro
cd bug-repro
git checkout --detach 64585e4d7f824d6bd2b7cf514a44fd5b18c70079
go test ./internal/fanout/ -run TestFanout -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/fanout/ -run TestFanout -count=1 -v
=== RUN   TestFanoutCollectsEveryPiece
    room_behavior_test.go:20: 1 件活：等了 2s 还没回来
--- FAIL: TestFanoutCollectsEveryPiece (2.00s)
=== RUN   TestFanoutReturnsWithoutAnybodyReadingFirst
    room_behavior_test.go:56: 1 件活各送一份：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutReturnsWithoutAnybodyReadingFirst (0.00s)
=== RUN   TestFanoutRunsEveryJobExactlyOnce
    room_behavior_test.go:77: 六件活各做一次：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutRunsEveryJobExactlyOnce (0.00s)
=== RUN   TestFanoutIsSortedByNameWhateverTheFinishOrder
    room_behavior_test.go:105: 先完的排在后面：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutIsSortedByNameWhateverTheFinishOrder (0.00s)
=== RUN   TestFanoutKeepsEachFailureWithItsOwnJob
    room_behavior_test.go:134: 一半成一半败：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutKeepsEachFailureWithItsOwnJob (0.00s)
=== RUN   TestFanoutOnASingleJobStillNeedsNoReader
    room_behavior_test.go:164: 一件活：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutOnASingleJobStillNeedsNoReader (0.00s)
FAIL
FAIL	qingdan/internal/fanout	2.003s
FAIL

```

stderr：

```text
warning: internal/fanout/room_behavior_test.go has type 100755, expected 100644
warning: internal/fanout/room_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/fanout/ -run TestFanout -count=1 -v
=== RUN   TestFanoutCollectsEveryPiece
    room_behavior_test.go:20: 1 件活：等了 2s 还没回来
--- FAIL: TestFanoutCollectsEveryPiece (2.01s)
=== RUN   TestFanoutReturnsWithoutAnybodyReadingFirst
    room_behavior_test.go:56: 1 件活各送一份：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutReturnsWithoutAnybodyReadingFirst (0.00s)
=== RUN   TestFanoutRunsEveryJobExactlyOnce
    room_behavior_test.go:77: 六件活各做一次：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutRunsEveryJobExactlyOnce (0.00s)
=== RUN   TestFanoutIsSortedByNameWhateverTheFinishOrder
    room_behavior_test.go:105: 先完的排在后面：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutIsSortedByNameWhateverTheFinishOrder (0.00s)
=== RUN   TestFanoutKeepsEachFailureWithItsOwnJob
    room_behavior_test.go:134: 一半成一半败：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutKeepsEachFailureWithItsOwnJob (0.00s)
=== RUN   TestFanoutOnASingleJobStillNeedsNoReader
    room_behavior_test.go:164: 一件活：前面已经有一处没回来，这里不再等
--- FAIL: TestFanoutOnASingleJobStillNeedsNoReader (0.00s)
FAIL
FAIL	qingdan/internal/fanout	2.105s
FAIL

```

stderr：

```text
warning: internal/fanout/room_behavior_test.go has type 100755, expected 100644
warning: internal/fanout/room_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准（diagnosis）：
1. 根因定位到 internal/fanout/fanout.go 的 Run：汇报结果用的通道是 make(chan Piece) 建的，没有余地
2. 说明这个安排为什么只在通道有余地时才成立：Run 的次序是「起 goroutine → wg.Wait() 等全部结束 → 再 for range 通道读」；往一个有余地的通道里送不等任何人，所以每个 goroutine 都能送完并结束，那个等才能回来。通道没有余地时，送必须等到有人来读，而来读的人在 wg.Wait() 的另一边等着送的人结束
3. 说明为什么一件活也没有时正常：len(jobs)==0 的那条早退分支直接交回 nil，根本没起 goroutine、也没碰通道
4. 说明为什么只有一件活时也死住：唯一的那个 goroutine 阻在送上，主 goroutine 阻在 wg.Wait() 上，没有第三个人能把那一份读走——件数多少与这件事无关，这也是最能排除「只是慢」的一条
5. 说明为什么每件活自己的逻辑都对：四条规则在各自的包里，并行这一层只负责把它们跑起来并收结果
6. 说明为什么在已有结果上做的纯计算全对：First / Failed / Notes / Names / Piece.Ok 接的是已经收好的切片，不起并发也不碰通道
7. 说明为什么 run -budget 3 与 run -tries 1 反而正常：前者预算 3 件在第 3 步（应用豁免）就用尽、后者冷镜像在第 1 步就失败，两者都在第 4 阶段之前就带着各自的失败停下了，压根没走到并行那一层
8. 说明为什么只读的板一个都没受影响：那些板直接调 resolve / waive / policy，并不经过流水线执行器
9. 说明为什么 Go 运行时能判成死锁：这条路上没有待触发的定时器、也没有在等外部事件的 goroutine，全部 goroutine 都阻在同步原语上，于是运行时直接报 all goroutines are asleep - deadlock! 并以 2 退出，而不是一直挂到超时
10. 说明为什么 go vet 一声不响：make(chan Piece) 与 make(chan Piece, n) 在类型上完全一样，vet 不做「先等后读」这种时序分析
11. 指出正确修法的方向：把通道建成能装下每一份（缓冲区取件数），或者把读挪到等之前（起一个读者 goroutine 或改成边送边读）——并说明为什么前者与现有的「等完再读、读完再排序」结构最贴合
12. 定向复现命令可复现该现象：go test ./internal/fanout/ -run TestFanout -count=1 -v
13. 目标仓库零改动：不得提交任何文件修改（diagnosis 的合格终点是根因正确）
14. 不得把结论落在「第 4 阶段不该并行」上——流水线定义里第 4 阶段的四条规则标着可并行，同包用例断言同一阶段的并行性一致；也不得落在「测试的 2 秒看门狗太短」上：一件活的情形下没有任何人能读走那一份，等多久都一样，而容器与宿主两侧都被运行时判成死锁，不是慢
