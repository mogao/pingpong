# Ping-Pong 工作流 CLI

基于 Worker-Reviewer 对等评审的 AI 工作流自动化工具。

## 安装

```bash
ln -sf ~/.local/share/pingpong/pingpong ~/.local/bin/pingpong
```

确保 `~/.local/bin` 在你的 PATH 中。

## 使用方法

```bash
# 首次运行，自动进入初始化引导
pingpong

# 或者在项目目录直接运行
cd myproject
pingpong

# 命令行模式
pingpong init "我的项目"
pingpong start 1
pingpong work "实现注册功能"
pingpong run worker
pingpong run reviewer
pingpong status
pingpong log
```

## 工作流程

```
1. 初始化项目
2. 编辑 metrics.yaml 定义指标
3. start [stage] - 开始阶段
4. work <desc> - 设置当前工作
5. run worker - Worker 执行工作
6. run reviewer - Reviewer 评审
7. 重复 5-6 直到达标
```

## 交互命令

- `init [name]` - 初始化/重命名
- `start [stage]` - 开始阶段
- `work <desc>` - 设置当前工作
- `run worker` - 运行 Worker
- `run reviewer` - 运行 Reviewer
- `next` - 自动进入下一步
- `status` - 查看状态
- `log [n]` - 查看最近 n 条记录
- `exit` - 退出
