# 机械臂多调用了 4 次工具，值不值？

Datawhale 第 87 期 · 机器人智能体实战 · Task 03 · 2026 年 12 月 20 日

种子 51 这个场景，顺序脚本调用了 12 次工具，编排循环用了 16 次。我觉得这 4 次花得挺值。前一个把红块放在桌垫上，后一个把它稳稳地叠在了绿块上。

不过我也想知道，出了问题，有没有办法少绕几步就纠正过来？

## 一、种子 51，差别出在第 6 次调用

两个程序的前 5 次调用顺序、参数和共同反馈都一致。前两次是在定位积木，所以这里第 5 次调用，就对应 Task01 里第 3 个动作。

**改变下一步动作的反馈是第 5 次下降时的 `reached=False`。** 当时 `position_error=0.009`，夹爪离抓取位置还差 9 毫米。

| 调用 | 顺序脚本 | 编排循环 |
| --- | --- | --- |
| 5 | 下降，没到位 | 下降，没到位 |
| 6 | 直接闭合夹爪 | 先抬回 60 mm 高处 |
| 7 | 抬起夹爪 | 重新定位红块 |
| 8 | 移到绿块上方 | 在红块上方换了约 90° 的抓取方向 |
| 9 | 下降准备放置 | 再次下降，到位，误差 0.1 mm |
| 10 | 松开夹爪 | 这时才闭合夹爪 |

![种子 51 的编排循环，夹爪抬起后换方向重试](seed-51-loop.gif)

有个细节，第 8 次调整方向也返回了 `reached=False`。看代码可以发现，程序在积木上方调整朝向时，只检查调用是否被受理。下降抓取时，才根据是否到位决定要不要重试。

| 程序 | 工具调用 | 最后一次调用的仿真时刻 | 独立评分 |
| --- | ---: | ---: | --- |
| 顺序脚本 | 12 | 9.530 秒 | 失败，红块没叠在绿块上 |
| 编排循环 | 16 | 11.325 秒 | 成功，红块稳定地叠在绿块上 |

这一次多花了 1.795 秒仿真时间，换来了一次成功。只看这一个场景，还不能说总体成功率提高了多少。

<details>
<summary>展开顺序脚本的 12 次调用与评分</summary>

~~~text
01   0.000 s  locate(color=red)
    → accepted=True, x=0.0998, y=0.1554, z=0.0160, yaw=1.8282
02   0.000 s  locate(color=green)
    → accepted=True, x=0.1404, y=0.0978, z=0.0160, yaw=-0.6094
03   0.600 s  set_gripper(state=open)
    → accepted=True, width=0.0716
04   3.100 s  move_gripper(x=0.0998, y=0.1554, z=0.0600, yaw=1.8282)
    → accepted=True, reached=True, position_error=0.0001
05   3.830 s  move_gripper(x=0.0998, y=0.1554, z=0.0120, yaw=1.8282)
    → accepted=True, reached=False, position_error=0.0090
06   4.430 s  set_gripper(state=close)
    → accepted=True, width=0.0330
07   5.160 s  move_gripper(x=0.0998, y=0.1554, z=0.0600)
    → accepted=True, reached=True, position_error=0.0001
08   6.250 s  move_gripper(x=0.1404, y=0.0978, z=0.0600)
    → accepted=True, reached=True, position_error=0.0001
09   6.640 s  move_gripper(x=0.1404, y=0.0978, z=0.0460)
    → accepted=True, reached=True, position_error=0.0001
10   7.240 s  set_gripper(state=open)
    → accepted=True, width=0.0716
11   7.780 s  move_gripper(x=0.1404, y=0.0978, z=0.0750)
    → accepted=True, reached=True, position_error=0.0001
12   9.530 s  rest()
    → accepted=True
脚本输出：完成
独立评分：失败：红色积木不在绿色积木上
~~~

</details>

<details>
<summary>展开编排循环的 16 次调用与评分</summary>

~~~text
01   0.000 s  locate(color=red)
    → accepted=True, finished=True, x=0.0998, y=0.1554, z=0.0160, yaw=1.8282
02   0.000 s  locate(color=green)
    → accepted=True, finished=True, x=0.1404, y=0.0978, z=0.0160, yaw=-0.6094
03   0.600 s  set_gripper(state=open)
    → accepted=True, finished=True, width=0.0716
04   3.100 s  move_gripper(x=0.0998, y=0.1554, z=0.0600, yaw=1.8282)
    → accepted=True, finished=True, reached=True, position_error=0.0001
05   3.830 s  move_gripper(x=0.0998, y=0.1554, z=0.0120, yaw=1.8282)
    → accepted=True, finished=True, reached=False, position_error=0.0090
06   4.560 s  move_gripper(x=0.0998, y=0.1554, z=0.0600)
    → accepted=True, finished=True, reached=True, position_error=0.0001
07   4.560 s  locate(color=red)
    → accepted=True, finished=True, x=0.0998, y=0.1553, z=0.0159, yaw=1.8285
08   4.815 s  move_gripper(x=0.0998, y=0.1553, z=0.0600, yaw=-2.8839)
    → accepted=True, finished=True, reached=False, position_error=0.0056
09   5.625 s  move_gripper(x=0.0998, y=0.1553, z=0.0120, yaw=-2.8839)
    → accepted=True, finished=True, reached=True, position_error=0.0001
10   6.225 s  set_gripper(state=close)
    → accepted=True, finished=True, width=0.0330
11   6.955 s  move_gripper(x=0.0998, y=0.1553, z=0.0600)
    → accepted=True, finished=True, reached=True, position_error=0.0001
12   8.045 s  move_gripper(x=0.1404, y=0.0978, z=0.0600)
    → accepted=True, finished=True, reached=True, position_error=0.0001
13   8.435 s  move_gripper(x=0.1404, y=0.0978, z=0.0460)
    → accepted=True, finished=True, reached=True, position_error=0.0001
14   9.035 s  set_gripper(state=open)
    → accepted=True, finished=True, width=0.0716
15   9.575 s  move_gripper(x=0.1404, y=0.0978, z=0.0750)
    → accepted=True, finished=True, reached=True, position_error=0.0001
16  11.325 s  rest()
    → accepted=True, finished=True
reason=done | 各个阶段都已完成
独立评分：成功：红色积木稳定地放在绿色积木上
~~~

</details>

## 二、种子 2，只改高度就能接着放

这次用的是课程提供的离线重放。大模型的决定已经录好了，重放时程序逐轮检查，在仿真中执行通过门控的动作。

| 调用 | 记录里的动作 | 结果 |
| --- | --- | --- |
| 7 | 夹着红块移到绿块上方，高度 70 mm | 到位 |
| 8 | 请求下降到 30 mm | 夹爪闭合时最低只能到 40 mm，门控拒绝 |
| 9 | 保持 x、y 和 yaw 不变，把目标高度改为 46 mm | 到位，误差 0.1 mm |
| 10 | 张开夹爪 | 放下红块 |

门控提示里有一句“先张开夹爪”。第 8 次调用没有执行，这时夹爪还在 70 毫米高的位置。要是直接松开，红块就会从高处掉下来。记录里，第 9 次只改了高度，到位以后第 10 次才松开。最终一共 12 次调用，循环报告 `done`，独立评分为成功。

![种子 2 的决策重放，调整目标高度后再放下红块](seed-2-replay.gif)

我觉得这里改一个参数就够了。门控指出高度有问题，水平位置和方向都能沿用。

<details>
<summary>展开03-种子2决策重放的 12 次调用与评分</summary>

~~~text
01   0.000 s  locate(color=red)
    → accepted=True, finished=True, x=0.1546, y=-0.0829, z=0.0160, yaw=1.9743
02   0.000 s  locate(color=green)
    → accepted=True, finished=True, x=0.1637, y=0.0408, z=0.0160, yaw=1.4361
03   0.600 s  set_gripper(state=open)
    → accepted=True, finished=True, width=0.0716
04   2.090 s  move_gripper(x=0.1546, y=-0.0829, yaw=1.9743, z=0.0600)
    → accepted=True, finished=True, reached=True, position_error=0.0001
05   2.820 s  move_gripper(x=0.1546, y=-0.0829, yaw=1.9743, z=0.0120)
    → accepted=True, finished=True, reached=True, position_error=0.0001
06   3.420 s  set_gripper(state=close)
    → accepted=True, finished=True, width=0.0330
07   5.555 s  move_gripper(x=0.1637, y=0.0408, z=0.0700)
    → accepted=True, finished=True, reached=True, position_error=0.0001
08   5.555 s  move_gripper(x=0.1637, y=0.0408, z=0.0300, yaw=1.4361)
    → accepted=False, reason=夹爪闭合时不能下降到 0.04 米以下，先张开夹爪
09   6.045 s  move_gripper(x=0.1637, y=0.0408, yaw=1.4361, z=0.0460)
    → accepted=True, finished=True, reached=True, position_error=0.0001
10   6.645 s  set_gripper(state=open)
    → accepted=True, finished=True, width=0.0716
11   7.185 s  move_gripper(x=0.1637, y=0.0408, z=0.0750)
    → accepted=True, finished=True, reached=True, position_error=0.0001
12   8.935 s  rest()
    → accepted=True, finished=True
reason=done | 红色积木已抓取并放置到绿色积木上，机械臂已收回。
独立评分：成功：红色积木稳定地放在绿色积木上
~~~

</details>

## 三、只给 5 轮预算，程序在哪里停？

再用种子 51，把上限设成 `--max-turns 5`。第 5 次下降仍然没到位，仿真时刻停在 **3.83 秒**。下一轮决策前，程序发现 5 轮已经用完，来不及发出第 6 次抬起夹爪的指令。

我做之前就觉得，预算用完了，程序应该停。至于任务成没成功，得看停下来的时候到底有没有叠好。这次连红块都还没抓起来。循环的结束原因是 `budget`，独立评分为失败。

<details>
<summary>展开02-种子51限制5轮的 5 次调用与评分</summary>

~~~text
01   0.000 s  locate(color=red)
    → accepted=True, finished=True, x=0.0998, y=0.1554, z=0.0160, yaw=1.8282
02   0.000 s  locate(color=green)
    → accepted=True, finished=True, x=0.1404, y=0.0978, z=0.0160, yaw=-0.6094
03   0.600 s  set_gripper(state=open)
    → accepted=True, finished=True, width=0.0716
04   3.100 s  move_gripper(x=0.0998, y=0.1554, z=0.0600, yaw=1.8282)
    → accepted=True, finished=True, reached=True, position_error=0.0001
05   3.830 s  move_gripper(x=0.0998, y=0.1554, z=0.0120, yaw=1.8282)
    → accepted=True, finished=True, reached=False, position_error=0.0090
reason=budget | 用完了 5 轮的预算
独立评分：失败：红色积木不在绿色积木上
~~~

</details>

## 我理解的“又快又准”

我希望智能体能提前想到哪些地方容易出问题，能避开的就提前避开。真碰到意外，也得知道该改哪一步。

种子 51 是夹爪已经往下走了，才发现没到位。这时候多花几次调用去重试，我觉得值。种子 2 是动作还没执行，门控就指出了高度问题，改一个参数就解决了。

我说的“走最短路径”，就是在能把事情做好的前提下，尽量少做没必要的动作。要验证这次的办法是不是最快，还得让不同策略在同一批场景里跑，再一起看成功率、调用次数和用时。

---

课程资料：[第 3 章 · 编排](https://datawhalechina.github.io/agentic-robotics/theory/chapter-03.html) · [实验 3 · 编排](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-03.html) · [Task03 Notebook](https://github.com/datawhalechina/agentic-robotics/blob/9cd63634d5cc784199ff4636484c9e45aaa4110d/team-learning/01-harness-so101/task03.ipynb) · [抓取决策源码](https://github.com/datawhalechina/agentic-robotics/blob/9cd63634d5cc784199ff4636484c9e45aaa4110d/experiments/03/stack_flow.py)

记录来自本机仿真，调用明细中的浮点参数和返回值保留四位小数，种子 2 使用课程预录决策。
