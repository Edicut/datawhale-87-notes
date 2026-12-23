# 9 个动作全通过，积木怎么还在桌上？

Datawhale 第 87 期 · 机器人智能体实战 · Task 04 · 2026 年 12 月 23 日

种子 594 的第一轮里，夹爪按要求抓取、移动、松开、抬起。9 个带效果检查的动作都通过了，最后红块中心却只有 **16 mm** 高，跟它放在桌上时差不多。叠好以后，这个数字应该接近 **48 mm**。

## 1. 同一个场景，允许重试几次才成功？

| 不重试 | 最多重试两次 |
| :---: | :---: |
| ![种子 594 不重试，红块落在桌面](retry-0.gif) | ![种子 594 最多重试两次，第三次抓放成功](retry-2.gif) |
| 首次放偏后停止 | 第三次抓放成功 |

| 重试上限 | 实际重试 | 工具调用 | 仿真结束时刻 | 原因 | 独立评分 |
| ---: | ---: | ---: | ---: | --- | --- |
| 0 | 0 | 13 | 6.460 秒 | `give_up` | 失败，红色积木不在绿色积木上 |
| 1 | 1 | 34 | 15.980 秒 | `give_up` | 失败，红色积木不在绿色积木上 |
| 2 | 2 | 51 | 23.660 秒 | `done` | 成功，红色积木稳定地放在绿色积木上 |

这里的次数按 Notebook 的统计代码逐条数 `tool_call`。本机第三组有 49 次常规调用和 2 次结束确认定位，共 51 次。课程小结写的是 50 次，表中保留本机实测值。

## 2. 哪一步发现了问题？

**先检查单个动作。** 移动后，程序用夹持点的实际坐标和目标坐标计算距离，误差不超过 2 mm 就算到位。开合夹爪后，程序检查夹爪宽度，闭合时超过 28 mm 作为夹住物体的判据，张开时要超过 50 mm。

**再检查积木。** 第 5 次调用结束时，夹爪位置误差只有 0.1 mm，绿块却从约 (139.8, −104.9) mm 移到了 (131.6, −120.3) mm。第 8 次调用仍把红块送到绿块原来的位置。夹爪到达了指定坐标，绿块已经移开了。

| 调用序号 | 运行记录 | 程序的处理 |
| --- | --- | --- |
| 12、13 | 放下并抬起后重新定位，红块中心约 15.8 mm，绿块可见 | 叠放检查失败。没有重试机会就放弃，有机会则从定位阶段重来 |
| 33、34 | 第一次重试后红块中心约 15.9 mm，绿块仍可见 | 上限为 1 时放弃，上限为 2 时继续 |
| 47、48 | 第二次重试后红块中心约 47.6 mm，绿块被遮住 | 通过叠放检查，收回机械臂 |
| 50、51 | 收回后再次定位两块积木，确认结果通过 | 循环以 `done` 结束，独立评分器再判定是否稳定 |

松爪并抬起后，流程会主动定位两块积木。只要红块中心偏离 48 mm 超过 5 mm，或者绿块仍然可见，叠放检查就不通过。看不到红块时，程序也不能确认成功。这个阶段没通过才会触发恢复，剩余重试次数为零时返回 `give_up`。

## 3. 同样超时，为什么一个继续移动，另一个直接下降？

把一次移动的时限设为 3 秒。两组的第 8 次调用都超时了，但第 9 次调用的选择不同。

| 种子 | accepted | finished | achieved | 停下时离目标多远 | 第 9 次调用 |
| --- | --- | --- | --- | ---: | --- |
| 602 | True | False | False | 101.3 mm | 继续移向同一个目标，随后到位 |
| 11 | True | False | True | 约 0.3 mm | 从 60 mm 的目标高度转入下降，目标改为 46 mm |

- `accepted` 表示请求通过了门控，可以执行。
- `finished` 表示这次调用有没有正常执行完。两次都因为超时中止。
- `achieved` 表示停下来后，实际位置是否已经满足目标。种子 11 已经进入 2 mm 容差范围，所以可以继续下降。种子 602 还差十多厘米，需要继续移动。

两组最终都通过了独立评分。和 [Task03 的五轮预算](../2026-12-20-task03/README.md) 对照，单次移动超时后，循环仍可以读取观测并做下一次决策。整个回合的轮数预算用完时，循环会在下一次决策前停止。

## 4. 报告完成后，再看一次积木

种子 16 使用课程预录决策离线重放。第 7.09 秒第一次报告完成，检查时红块中心只有约 16 mm，程序拒绝结束。到第 13.08 秒第二次报告完成，红块中心约 48 mm，绿块被遮住，确认通过，独立评分也通过。

这两组结果放在一起很有意思。种子 594 第一轮的动作都通过了，任务仍可能失败。种子 11 的动作超时了，目标却已经达成。下一步该做什么，得看要检查的对象。移动看夹持点，叠放看积木，决定是否重试还要看剩余次数。

## 运行记录

以下数据由 Codex 在本机按课程脚本离线运行并整理，未调用在线模型。展开可查看运行参数、每次工具调用的仿真时刻、参数、返回值与独立评分。浮点数最多保留五位小数，序号按日志顺序排列。

<details>
<summary>种子 594 · 重试上限 0　｜　13 次工具调用</summary>

~~~text
python 04/run.py 594 --retries 0
give_up：放到绿色积木上：红色积木的中心高 0.016 米，不在叠放的高度 0.048 米上
独立评分：失败：红色积木不在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.19027,"y":-0.05363,"z":0.016,"yaw":-2.7887}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13976,"y":-0.10485,"z":0.016,"yaw":-2.18518}
03   0.600 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
04   1.690 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   2.420 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.012,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
06   3.020 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0329,"achieved":true}
07   3.750 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   4.930 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
09   5.320 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10   5.920 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
11   6.460 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
12   6.460 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16025,"y":-0.09169,"z":0.01577,"yaw":-3.01121}
13   6.460 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13153,"y":-0.12032,"z":0.01589,"yaw":-2.05705}
结束　6.460 s　give_up
~~~

</details>

<details>
<summary>种子 594 · 重试上限 1　｜　34 次工具调用</summary>

~~~text
python 04/run.py 594 --retries 1
give_up：放到绿色积木上：红色积木的中心高 0.016 米，不在叠放的高度 0.048 米上，已经重试 1 次
独立评分：失败：红色积木不在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.19027,"y":-0.05363,"z":0.016,"yaw":-2.7887}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13976,"y":-0.10485,"z":0.016,"yaw":-2.18518}
03   0.600 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
04   1.690 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   2.420 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.012,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
06   3.020 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0329,"achieved":true}
07   3.750 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   4.930 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
09   5.320 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10   5.920 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
11   6.460 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
12   6.460 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16025,"y":-0.09169,"z":0.01577,"yaw":-3.01121}
13   6.460 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13153,"y":-0.12032,"z":0.01589,"yaw":-2.05705}
14   6.460 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16025,"y":-0.09169,"z":0.01577,"yaw":-3.01121}
15   6.460 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13153,"y":-0.12032,"z":0.01589,"yaw":-2.05705}
16   7.060 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
17   7.775 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.06,"yaw":-3.01121}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
18   8.505 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.012,"yaw":-3.01121}
    → {"accepted":true,"finished":true,"reached":false,"position_error":0.0248,"achieved":false,"reason":"夹持点离目标 24.7 mm"}
19   9.295 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
20   9.295 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.15046,"y":-0.09137,"z":0.01589,"yaw":-1.05403}
21   9.680 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.06,"yaw":0.51677}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
22  10.410 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.012,"yaw":0.51677}
    → {"accepted":true,"finished":true,"reached":false,"position_error":0.0286,"achieved":false,"reason":"夹持点离目标 28.6 mm"}
23  11.240 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
24  11.240 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.13358,"y":-0.09059,"z":0.01589,"yaw":2.7275}
25  11.720 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.06,"yaw":-2.77029}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
26  12.450 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.012,"yaw":-2.77029}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0002,"achieved":true}
27  13.050 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0344,"achieved":true}
28  13.780 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
29  14.450 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
30  14.840 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
31  15.440 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
32  15.980 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
33  15.980 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.11907,"y":-0.10355,"z":0.01589,"yaw":-0.7789}
34  15.980 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13577,"y":-0.13995,"z":0.01589,"yaw":-0.79121}
结束　15.980 s　give_up
~~~

</details>

<details>
<summary>种子 594 · 重试上限 2　｜　51 次工具调用</summary>

~~~text
python 04/run.py 594 --retries 2
done：各个阶段都已完成
独立评分：成功：红色积木稳定地放在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.19027,"y":-0.05363,"z":0.016,"yaw":-2.7887}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13976,"y":-0.10485,"z":0.016,"yaw":-2.18518}
03   0.600 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
04   1.690 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   2.420 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.012,"yaw":-2.7887}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
06   3.020 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0329,"achieved":true}
07   3.750 s  move_gripper {"x":0.19027,"y":-0.05363,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   4.930 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
09   5.320 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10   5.920 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
11   6.460 s  move_gripper {"x":0.13976,"y":-0.10485,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
12   6.460 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16025,"y":-0.09169,"z":0.01577,"yaw":-3.01121}
13   6.460 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13153,"y":-0.12032,"z":0.01589,"yaw":-2.05705}
14   6.460 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16025,"y":-0.09169,"z":0.01577,"yaw":-3.01121}
15   6.460 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13153,"y":-0.12032,"z":0.01589,"yaw":-2.05705}
16   7.060 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
17   7.775 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.06,"yaw":-3.01121}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
18   8.505 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.012,"yaw":-3.01121}
    → {"accepted":true,"finished":true,"reached":false,"position_error":0.0248,"achieved":false,"reason":"夹持点离目标 24.7 mm"}
19   9.295 s  move_gripper {"x":0.16025,"y":-0.09169,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
20   9.295 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.15046,"y":-0.09137,"z":0.01589,"yaw":-1.05403}
21   9.680 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.06,"yaw":0.51677}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
22  10.410 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.012,"yaw":0.51677}
    → {"accepted":true,"finished":true,"reached":false,"position_error":0.0286,"achieved":false,"reason":"夹持点离目标 28.6 mm"}
23  11.240 s  move_gripper {"x":0.15046,"y":-0.09137,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
24  11.240 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.13358,"y":-0.09059,"z":0.01589,"yaw":2.7275}
25  11.720 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.06,"yaw":-2.77029}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
26  12.450 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.012,"yaw":-2.77029}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0002,"achieved":true}
27  13.050 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0344,"achieved":true}
28  13.780 s  move_gripper {"x":0.13358,"y":-0.09059,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
29  14.450 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
30  14.840 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
31  15.440 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
32  15.980 s  move_gripper {"x":0.13153,"y":-0.12032,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
33  15.980 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.11907,"y":-0.10355,"z":0.01589,"yaw":-0.7789}
34  15.980 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13577,"y":-0.13995,"z":0.01589,"yaw":-0.79121}
35  15.980 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.11907,"y":-0.10355,"z":0.01589,"yaw":-0.7789}
36  15.980 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.13577,"y":-0.13995,"z":0.01589,"yaw":-0.79121}
37  16.580 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
38  17.220 s  move_gripper {"x":0.11907,"y":-0.10355,"z":0.06,"yaw":-0.7789}
    → {"accepted":true,"finished":true,"reached":false,"position_error":0.0063,"achieved":false,"reason":"夹持点离目标 6.3 mm"}
39  17.545 s  move_gripper {"x":0.11907,"y":-0.10355,"z":0.06,"yaw":-0.7789}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
40  18.275 s  move_gripper {"x":0.11907,"y":-0.10355,"z":0.012,"yaw":-0.7789}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
41  18.875 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.035,"achieved":true}
42  19.605 s  move_gripper {"x":0.11907,"y":-0.10355,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
43  20.380 s  move_gripper {"x":0.13577,"y":-0.13995,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
44  20.770 s  move_gripper {"x":0.13577,"y":-0.13995,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
45  21.370 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
46  21.910 s  move_gripper {"x":0.13577,"y":-0.13995,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
47  21.910 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.13533,"y":-0.14272,"z":0.04757,"yaw":-0.59857}
48  21.910 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
49  23.660 s  rest {}
    → {"accepted":true,"finished":true}
50  23.660 s  确认阶段 locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.13533,"y":-0.14272,"z":0.04757,"yaw":-0.59857}
51  23.660 s  确认阶段 locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
23.660 s　结束确认　True　红色积木的中心高 0.048 米，绿色积木被它盖住了
结束　23.660 s　done
~~~

</details>

<details>
<summary>602 · 移动时限 3 秒　｜　17 次工具调用</summary>

~~~text
python 04/run.py 602 --move-limit 3
done：各个阶段都已完成
独立评分：成功：红色积木稳定地放在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.1028,"y":0.14268,"z":0.016,"yaw":2.03219}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.06729,"y":-0.17416,"z":0.016,"yaw":1.05896}
03   0.600 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
04   3.100 s  move_gripper {"x":0.1028,"y":0.14268,"z":0.06,"yaw":2.03219}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   3.830 s  move_gripper {"x":0.1028,"y":0.14268,"z":0.012,"yaw":2.03219}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
06   4.430 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0329,"achieved":true}
07   5.160 s  move_gripper {"x":0.1028,"y":0.14268,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   8.415 s  move_gripper {"x":0.06729,"y":-0.17416,"z":0.06}
    → {"accepted":true,"finished":false,"reason":"超过了 3 秒的时限，机械臂停在了当时的位置；夹持点离目标 101.3 mm","achieved":false}
09   9.715 s  move_gripper {"x":0.06729,"y":-0.17416,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10  10.105 s  move_gripper {"x":0.06729,"y":-0.17416,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0002,"achieved":true}
11  10.705 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
12  11.245 s  move_gripper {"x":0.06729,"y":-0.17416,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
13  11.245 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.07296,"y":-0.17904,"z":0.04763,"yaw":2.24493}
14  11.245 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
15  12.995 s  rest {}
    → {"accepted":true,"finished":true}
16  12.995 s  确认阶段 locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.07296,"y":-0.17904,"z":0.04763,"yaw":2.24493}
17  12.995 s  确认阶段 locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
12.995 s　结束确认　True　红色积木的中心高 0.048 米，绿色积木被它盖住了
结束　12.995 s　done
~~~

</details>

<details>
<summary>11 · 移动时限 3 秒　｜　16 次工具调用</summary>

~~~text
python 04/run.py 11 --move-limit 3
done：各个阶段都已完成
独立评分：成功：红色积木稳定地放在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.12289,"y":0.15409,"z":0.016,"yaw":-2.33257}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.15712,"y":-0.09515,"z":0.016,"yaw":-2.61935}
03   0.600 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
04   3.025 s  move_gripper {"x":0.12289,"y":0.15409,"z":0.06,"yaw":-2.33257}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   3.755 s  move_gripper {"x":0.12289,"y":0.15409,"z":0.012,"yaw":-2.33257}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
06   4.355 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.033,"achieved":true}
07   5.085 s  move_gripper {"x":0.12289,"y":0.15409,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   8.340 s  move_gripper {"x":0.15712,"y":-0.09515,"z":0.06}
    → {"accepted":true,"finished":false,"reason":"超过了 3 秒的时限，机械臂停在了当时的位置","achieved":true}
09   8.730 s  move_gripper {"x":0.15712,"y":-0.09515,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10   9.330 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
11   9.870 s  move_gripper {"x":0.15712,"y":-0.09515,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
12   9.870 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.15721,"y":-0.09487,"z":0.04768,"yaw":-2.118}
13   9.870 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
14  11.620 s  rest {}
    → {"accepted":true,"finished":true}
15  11.620 s  确认阶段 locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.15721,"y":-0.09487,"z":0.04768,"yaw":-2.118}
16  11.620 s  确认阶段 locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
11.620 s　结束确认　True　红色积木的中心高 0.048 米，绿色积木被它盖住了
结束　11.620 s　done
~~~

</details>

<details>
<summary>种子 16 · 离线重放　｜　24 次工具调用</summary>

~~~text
python 04/run.py 16 replay
done：已把红色积木放到绿色积木上。
独立评分：成功：红色积木稳定地放在绿色积木上
01   0.000 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.185,"y":-0.03161,"z":0.016,"yaw":-2.55051}
02   0.000 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.17109,"y":0.05235,"z":0.016,"yaw":-3.00553}
03   0.790 s  move_gripper {"x":0.185,"y":-0.0316,"z":0.06,"yaw":-2.5505}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
04   1.520 s  move_gripper {"x":0.185,"y":-0.0316,"z":0.012,"yaw":-2.5505}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
05   2.120 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0329,"achieved":true}
06   3.810 s  move_gripper {"x":0.1711,"y":0.0523,"z":0.06,"yaw":-3.0055}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
07   4.200 s  move_gripper {"x":0.1711,"y":0.0523,"z":0.046,"yaw":-3.0055}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
08   4.800 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
09   5.340 s  move_gripper {"x":0.1711,"y":0.0523,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
10   7.090 s  rest {}
    → {"accepted":true,"finished":true}
11   7.090 s  确认阶段 locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16673,"y":0.04249,"z":0.01589,"yaw":0.21761}
12   7.090 s  确认阶段 locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.1701,"y":0.0848,"z":0.01589,"yaw":2.94054}
13   7.090 s  locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.16673,"y":0.04249,"z":0.01589,"yaw":0.21761}
14   7.090 s  locate {"color":"green"}
    → {"accepted":true,"finished":true,"x":0.1701,"y":0.0848,"z":0.01589,"yaw":2.94054}
15   7.690 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
16   8.920 s  move_gripper {"x":0.1667,"y":0.0425,"yaw":0.2176,"z":0.06}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
17   9.650 s  move_gripper {"x":0.1667,"y":0.0425,"z":0.012,"yaw":0.2176}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
18  10.250 s  set_gripper {"state":"close"}
    → {"accepted":true,"finished":true,"width":0.0327,"achieved":true}
19  11.550 s  move_gripper {"x":0.1701,"y":0.0848,"z":0.06,"yaw":2.9405}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
20  11.940 s  move_gripper {"x":0.1701,"y":0.0848,"yaw":2.9405,"z":0.046}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
21  12.540 s  set_gripper {"state":"open"}
    → {"accepted":true,"finished":true,"width":0.0716,"achieved":true}
22  13.080 s  move_gripper {"x":0.1701,"y":0.0848,"z":0.075}
    → {"accepted":true,"finished":true,"reached":true,"position_error":0.0001,"achieved":true}
23  13.080 s  确认阶段 locate {"color":"red"}
    → {"accepted":true,"finished":true,"x":0.17054,"y":0.08483,"z":0.04765,"yaw":-0.0021}
24  13.080 s  确认阶段 locate {"color":"green"}
    → {"accepted":true,"finished":true,"visible":false}
7.090 s　结束确认　False　红色积木的中心高 0.016 米，不在叠放的高度 0.048 米上
13.080 s　结束确认　True　红色积木的中心高 0.048 米，绿色积木被它盖住了
结束　13.080 s　done
~~~

</details>

---

课程来源：[第 4 章 · 监控与恢复](https://datawhalechina.github.io/agentic-robotics/theory/chapter-04.html) · [实验 4](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-04.html) · [Task04 Notebook](https://github.com/datawhalechina/agentic-robotics/blob/9cd63634d5cc784199ff4636484c9e45aaa4110d/team-learning/01-harness-so101/task04.ipynb) · [叠放检查与恢复](https://github.com/datawhalechina/agentic-robotics/blob/9cd63634d5cc784199ff4636484c9e45aaa4110d/experiments/04/stack_flow.py) · [动作效果判据](https://github.com/datawhalechina/agentic-robotics/blob/9cd63634d5cc784199ff4636484c9e45aaa4110d/experiments/robots/so101/tools.py)
