![Zhaoqi Duan · 机器人学习与灵巧操作](assets/header.svg)

[English](README.md) · **简体中文**

你好，我是 Zhaoqi。我用强化学习研究机械臂和灵巧手如何配合抓取物体，也写一些方便真机测试的桌面工具。

## [DexRobot · 在 MuJoCo 里训练灵巧手抓取](https://github.com/Zachary-Duan/dexrobot_rl_mujoco)

物体离开桌面时，怎么判断它是被稳稳抓住了，还是刚好弹了起来？我在仿真环境里设了一个条件，物体要**连续 10 步**保持抬起状态。每一步都要有至少两个触觉传感器检测到接触，物体的移动速度也要足够低。

我用 PPO 在多个并行仿真环境中训练同一个策略，让它同时控制机械臂和灵巧手。

[查看抓取环境](https://github.com/Zachary-Duan/dexrobot_rl_mujoco/blob/main/dexrobot_mujoco/rl/grasp_env.py) · [查看 PPO 训练脚本](https://github.com/Zachary-Duan/dexrobot_rl_mujoco/blob/main/scripts/train_grasp_ppo.py)

## 其他项目

- **[从零学强化学习](https://github.com/Zachary-Duan/RL_base_learning)** — 我的学习笔记和 Python 实验。从用 Q 表走出 [FrozenLake 冰湖](https://github.com/Zachary-Duan/RL_base_learning/blob/main/FrozenLake.py)，到用 PyTorch 实现 DQN，让 [CartPole 小车](https://github.com/Zachary-Duan/RL_base_learning/blob/main/DQN_cartpole.py) 保持杆子直立。
- **[iPhone 定位控制台](https://github.com/Zachary-Duan/location_change)** — 用 USB 连接自己的 iPhone，在电脑的本地地图上选择测试位置。支持 macOS 和 Windows（测试版）。[使用指南与下载](https://zachary-duan.github.io/location_change/)
