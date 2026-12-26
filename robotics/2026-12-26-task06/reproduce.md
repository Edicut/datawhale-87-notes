# 复现说明 · 同一块移动的红积木，为什么一组抓空、一组成功？

使用课程提供的 SO-101 仿真。两次使用种子 1，传送带默认 1 cm/s，上层决策延迟 1 秒。仅改变是否启用高频下层。无需模型密钥、GPU 或实物。

## 1. 准备

使用 [课程仓库的本次版本](https://github.com/datawhalechina/agentic-robotics/tree/9cd63634d5cc784199ff4636484c9e45aaa4110d)。已有课程环境可直接进入仓库的 `experiments` 目录，确保当前终端使用安装了仿真依赖的 Python。首次安装见[环境准备](https://datawhalechina.github.io/agentic-robotics/simulation/setup.html)。

本机使用 Windows、Python 3.12.14、MuJoCo 3.8.1、NumPy 2.5.5 和 Pillow 12.3.0。新环境在仓库根目录执行以下命令，已配好可跳过。

~~~sh
cd experiments
python -m pip install -r requirements.txt
python robots/so101/fetch_model.py
~~~

## 2. 先复现失败

下面的输出目录须与已有实验区分。目录已存在时，换一个新名字，同时修改对应评分命令。

~~~sh
python 06/run.py 1 --task belt --no-lower --latency 1 --out 06/out/exchange-single
python grader/belt.py 06/out/exchange-single
~~~

打开 `06/out/exchange-single/record.jsonl`。对照[本组失败日志](logs/limited.jsonl)。第 4、5、6 次调用都在重新定位红块，仿真时刻约 4.60、5.60、6.60 秒。坐标有效期为 0.5 秒，下一次决策要等 1 秒。预期结束为 give_up，独立评分失败。

## 3. 同一场景开启高频下层

~~~sh
python 06/run.py 1 --task belt --latency 1 --out 06/out/exchange-tracking
python grader/belt.py 06/out/exchange-tracking
~~~

打开 `06/out/exchange-tracking/record.jsonl`。对照[本组恢复日志](logs/track.jsonl)。第 3 次调用发出 grasp，第 5 次调用 query 返回 achieved=true，最后 done，独立评分成功。这里的恢复是改变策略后重跑同一布局，两个回合相互独立。

## 4. 回传哪些结果

请提供课程版本、两条运行命令、对应的两份独立评分、首次不同的调用序号及日志片段。若数值不同，请一并说明 Python 与 MuJoCo 版本，保留实际结果即可。无需分享环境变量、密钥或账号信息。

| 核对项 | 本组单层 | 本组分层 | 对方实测 |
| --- | --- | --- | --- |
| 工具调用数 | 6 | 14 | 待交换 |
| 关键记录 | 连续 3 次重定位 | 第 5 次调用确认抓取达成 | 待交换 |
| 停止原因 | give_up | done | 待交换 |
| 独立评分 | 失败 | 成功 | 待交换 |
