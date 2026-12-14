![Zhaoqi Duan · Robot learning and dexterous manipulation](assets/header.svg)

**English** · [简体中文](README.zh-CN.md)

Hi, I’m Zhaoqi. I use reinforcement learning to explore how a robot arm and a dexterous hand can work together to pick things up. I also build desktop tools for testing on real devices.

## [DexRobot · Grasping in MuJoCo](https://github.com/Zachary-Duan/dexrobot_rl_mujoco)

How do you tell a steady grasp from a lucky bounce? In my MuJoCo environment, the hand has to keep the object lifted for **10 consecutive steps**. At each step, at least two touch sensors must register contact and the object must be moving slowly.

I train the arm and hand together with PPO in parallel simulations.

[Explore the grasp environment](https://github.com/Zachary-Duan/dexrobot_rl_mujoco/blob/main/dexrobot_mujoco/rl/grasp_env.py) · [PPO training script](https://github.com/Zachary-Duan/dexrobot_rl_mujoco/blob/main/scripts/train_grasp_ppo.py)

## More projects

- **[Reinforcement learning from scratch](https://github.com/Zachary-Duan/RL_base_learning)** — My notes and Python experiments, from a Q-table on [FrozenLake](https://github.com/Zachary-Duan/RL_base_learning/blob/main/FrozenLake.py) to a PyTorch DQN that balances a pole on [CartPole](https://github.com/Zachary-Duan/RL_base_learning/blob/main/DQN_cartpole.py).
- **[iPhone Location Console](https://github.com/Zachary-Duan/location_change)** — Connect an iPhone over USB and pick a test location on a local map. [Setup guide and downloads](https://zachary-duan.github.io/location_change/) for macOS and Windows (beta).
