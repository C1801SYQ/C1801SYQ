# <img src="./mark.svg" width="32" height="32" alt=""> C1801SYQ

**Robotics, reinforcement learning and applied AI · 机器人、强化学习与智能应用**

[Explore my interactive portfolio](https://c1801syq.github.io/) · [中文作品集](https://c1801syq.github.io/zh.html)

## [构型 · Robot design workbench](https://github.com/C1801SYQ/idea2)

I built an offline workbench that turns a Chinese description into a parametric robot model. Inspect the parts, assemble a two-link arm in seven steps, then export STEP, URDF or SDF.

我做的离线工作台能把中文描述转成参数化机器人模型。可以逐件查看零件，分七步装好二连杆机械臂，再导出 CAD 和仿真文件。

## G1 · H2 · Go2

**Locomotion training · 运动训练**

I train G1 and H2 humanoids for bipedal motion and Go2 for quadrupedal locomotion. My [G1 running project](https://github.com/C1801SYQ/g1_running) adapts Zolkin1/robot_rl and fan-ziqi/rl_sar for a 29-DOF running policy, with steering tests in MuJoCo.

我做 G1、H2 人形机器人的双足运动训练和 Go2 四足机器人的运动训练。[G1 跑步项目](https://github.com/C1801SYQ/g1_running)基于上述两个框架改编，用强化学习训练 29 自由度跑步策略，在 MuJoCo 仿真里测试航向修正。

<img src="https://c1801syq.github.io/stride.svg" width="500" alt="G1 and H2 humanoids and the Go2 quadruped · G1、H2 人形与 Go2 四足机器人示意图">

*Concept illustration · 机型示意图*

## More projects · 更多项目

- **[小予 · SoulCompanion AI](https://github.com/C1801SYQ/SoulCompanion-AI)** combines visual, voice and environmental cues to drive light and motion. 这个陪伴机器人研究原型用呼吸灯与头部动作回应多模态信号。
- **[Highway lane changes · 高速变道仿真](https://github.com/C1801SYQ/highway-lane-change)** compares DQN and PPO in simulated traffic. 我在车道封闭和前车急刹等场景中对比两种策略的变道决策。

<details>
<summary>ROS contributions · ROS 开源贡献</summary>

[rqt_bag #258](https://github.com/ros-visualization/rqt_bag/pull/258) · [perception_pcl #563](https://github.com/ros-perception/perception_pcl/pull/563) · [nmea_navsat_driver #201](https://github.com/ros-drivers/nmea_navsat_driver/pull/201)

</details>
