# robot-test-craft

用于学习 Python 测试、CI/CD 和 HALO 人形机器人在 MuJoCo 中的仿真与训练。

## 目标

- 学习 pytest、测试框架开发和 CI/CD。
- 学习 HALO 与 Unitree G1 的 MuJoCo 仿真、控制和调试。
- 为后续 PyTorch 训练、ONNX 部署和实验复现建立规范工作流。

## 目录

```text
robot-test-craft/
├── docs/                    # 项目与 Git 管理文档
├── halo_mujoco/ml-halo/     # HALO fork 子模块
└── learn/                   # pytest 学习与通用测试
```

## 开发文档

- [Git 管理规范](docs/GIT_MANAGEMENT.md)
- [HALO 与 G1 仿真学习指南](halo_mujoco/ml-halo/HALO_LEARNING_GUIDE_zh-CN.md)
- [PyTorch 与 TensorRT 学习指南](halo_mujoco/ml-halo/PYTORCH_TENSORRT_LEARNING_GUIDE_zh-CN.md)

## 获取代码

```bash
git clone --recurse-submodules \
  git@github.com:Asocialist/robot-test-craft.git
```
