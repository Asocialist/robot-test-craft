# Git 管理规范

本文档说明 `robot-test-craft` 的仓库结构、日常提交方式、HALO 子模块管理和官方上游同步流程。

## 1. 仓库结构

本项目由两个关联的 Git 仓库组成：

| 目录 | GitHub 仓库 | 作用 |
|---|---|---|
| `robot-test-craft/` | `Asocialist/robot-test-craft` | 主仓库，保存项目目标、文档、通用测试和学习实验 |
| `robot-test-craft/halo_mujoco/ml-halo/` | `Asocialist/ml-halo` | HALO 源码 fork，用于源码阅读、修改和训练实验 |

主仓库通过 Git submodule 固定 HALO 的提交，不会重复保存 HALO 的源码和历史。

HALO 子仓库有两个远端：

```text
origin    https://github.com/Asocialist/ml-halo.git
upstream  https://github.com/apple-aiml-research/ml-halo.git
```

- `origin` 是自己的 fork，用于提交和推送自己的工作。
- `upstream` 是 Apple 官方仓库，只用于读取和合并更新。
- 不要执行 `git push upstream`，否则可能误操作官方仓库；普通 fork 账号也没有写入权限。

## 2. 获取代码

第一次克隆主项目时必须同时初始化子模块：

```bash
git clone --recurse-submodules \
  git@github.com:Asocialist/robot-test-craft.git
cd robot-test-craft
```

如果已经克隆了主仓库，但 HALO 目录为空：

```bash
git submodule update --init --recursive
```

子模块默认可能处于 detached HEAD 状态。需要修改 HALO 时，先切换到具体分支：

```bash
cd halo_mujoco/ml-halo
git switch main
```

## 3. 一次开始工作前的检查

进入对应仓库后先检查状态：

```bash
git status
git branch -vv
git remote -v
```

主仓库和子仓库不应在开始新任务时存在来源不明的未提交修改。若存在修改，应先确认、提交或保存，不要直接执行 `git reset --hard`。

同步自己的远端：

```bash
git pull --ff-only origin main
```

如果 `--ff-only` 失败，说明本地 `main` 和远端产生了分叉。应先检查日志并决定合并还是变基，不要盲目强制推送：

```bash
git fetch origin
git log --oneline --graph --decorate --all -20
```

## 4. 推荐分支方式

`main` 用于稳定、可复现的版本。学习和训练工作使用单独分支：

```text
study/pd-stand
study/motion-loader
test/observation-builder
train/tracker-smoke-test
```

开始一个新实验：

```bash
cd halo_mujoco/ml-halo
git switch main
git pull --ff-only origin main
git switch -c study/pd-stand
```

完成后推送分支：

```bash
git add <files>
git commit -m "feat: add G1 PD stand controller"
git push -u origin study/pd-stand
```

实验稳定并经过验证后，再将分支合并到 `main`。训练失败的代码或临时调试记录不要直接混入稳定分支。

## 5. 修改主仓库

主仓库保存文档、通用 pytest 代码和项目级实验入口：

```bash
cd ~/workplace/robot-test-craft
git switch main
git pull --ff-only origin main

git add <files>
git commit -m "docs: update project workflow"
git push origin main
```

提交前至少检查：

```bash
git diff --check
git status
git diff --stat
git diff
```

## 6. 修改 HALO 并同步父仓库

HALO 是独立仓库。只推送 HALO 不会更新主仓库记录的 HALO 版本，需要两步提交。

### 第一步：提交并推送 HALO

```bash
cd ~/workplace/robot-test-craft/halo_mujoco/ml-halo

git status
git add <files>
git commit -m "feat: add MuJoCo PD stand experiment"
git push origin HEAD
```

### 第二步：在主仓库更新 submodule 指针

```bash
cd ~/workplace/robot-test-craft

git status
git add halo_mujoco/ml-halo
git commit -m "chore: update HALO submodule"
git push origin main
```

主仓库记录的是 HALO 的具体 commit，不是分支名。即使 HALO 分支后续继续变化，主仓库仍会固定在此前提交，直到再次提交 submodule 指针。

## 7. 同步官方 HALO 更新

先拉取官方更新：

```bash
cd ~/workplace/robot-test-craft/halo_mujoco/ml-halo
git fetch upstream
```

将官方更新合并到自己的 `main`：

```bash
git switch main
git merge upstream/main
git push origin main
```

如果使用实验分支：

```bash
git switch study/pd-stand
git merge upstream/main
git push origin HEAD
```

处理顺序是：

1. 查看官方更新内容。
2. 合并或变基到自己的工作分支。
3. 运行相关测试或 MuJoCo smoke test。
4. 推送自己的 fork。
5. 在主仓库提交新的 submodule 指针。

GitHub 页面上的 `Sync fork` 也可以更新没有本地自定义提交的 `main`，但涉及自己的修改时，命令行合并更容易检查和解决冲突。

## 8. Commit 规范

推荐使用简短的英文类型前缀，描述采用明确动词：

```text
feat: add G1 PD stand controller
fix: correct quaternion conversion
test: add observation shape tests
docs: document submodule workflow
chore: update HALO submodule
ci: run pytest on pull requests
```

一个 commit 应完成一个清晰目的，不要把源码修改、训练数据、格式化结果和无关文档混在一起。

## 9. 训练数据与模型管理

Git 只保存可审查的源码、配置和测试：

```text
代码、配置、测试              → Git
小型可复现样例                → Git 或 Git LFS
动作 CSV、训练数据集          → 本地或外部存储
checkpoint、ONNX、训练日志    → 外部存储
```

建议将外部文件放在仓库之外：

```text
~/datasets/halo/
~/checkpoints/halo/
~/runs/halo/
```

不要提交以下内容：

```text
__pycache__/
.pytest_cache/
*.pyc
训练输出目录
大型 checkpoint
个人环境文件
包含密钥或令牌的文件
```

HALO 的 `.gitignore` 已忽略部分输出和缓存。新增训练流程时，应确保配置可以复现实验，模型和数据可通过路径或外部存储标识恢复。

## 10. 常见问题

### `Repository not found`

常见原因：

- GitHub fork 尚未创建。
- 仓库名称或账号拼写错误。
- SSH 密钥没有对应账号权限。
- 仓库是私有仓库，但当前 SSH 身份无权访问。

先检查：

```bash
git remote -v
git ls-remote origin HEAD
```

### `Everything up-to-date`

该提示通常表示没有新的 commit，而不是修改丢失。staged 或未提交修改不会因为执行 `git push` 自动推送：

```bash
git status
git log -1 --oneline
```

### 主仓库中的 HALO 显示为未跟踪目录

这说明它还没有正确登记为 submodule。确认 HALO 内已有独立 `.git` 后，在主仓库执行：

```bash
git submodule add -f \
  git@github.com:Asocialist/ml-halo.git \
  halo_mujoco/ml-halo
git submodule absorbgitdirs halo_mujoco/ml-halo
```

### 主仓库看不到 HALO 的新提交

先在 HALO 中确认提交已推送，再回到主仓库：

```bash
git add halo_mujoco/ml-halo
git commit -m "chore: update HALO submodule"
git push origin main
```

### submodule 状态前面显示 `-`

表示主仓库已记录子模块，但本地尚未初始化。执行：

```bash
git submodule init
git submodule update
git submodule status
```

### submodule 处于 detached HEAD

这是正常检查状态，但直接提交可能产生游离提交。需要修改时先切换到已有分支或创建新分支：

```bash
git switch main
git switch -c study/my-experiment
```

### submodule 显示脏状态

进入 HALO 检查：

```bash
cd halo_mujoco/ml-halo
git status
```

先在子仓库提交或保存修改，再回到主仓库提交新的 submodule 指针。

## 11. 推送前检查清单

HALO 子仓库：

```bash
cd ~/workplace/robot-test-craft/halo_mujoco/ml-halo
git status
git diff --check
git log -1 --oneline
git push origin HEAD
```

主仓库：

```bash
cd ~/workplace/robot-test-craft
git status
git submodule status
git diff --check
git add <files> halo_mujoco/ml-halo
git commit -m "<message>"
git push origin main
```

推送后检查远端引用：

```bash
git ls-remote origin refs/heads/main
git status
```

如果用于训练或复现实验，还应记录：

- commit hash；
- 分支名称；
- 环境及依赖版本；
- 使用的数据版本或路径；
- checkpoint 版本；
- 关键配置和随机种子；
- 测试或评估结果。
