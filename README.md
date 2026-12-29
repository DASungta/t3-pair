# t3-pair

在 T3 Code 中让两个模型协作完成一个任务。一个模型推进工作，另一个独立核对需求和证据。发现会影响结果的问题时，搭档可以在执行过程中直接提醒对方。

## 怎么用

**主控与复核**适合紧密关联的改动。当前会话负责交付，另一个模型只读复核。

> 用 $t3-pair 修复列表刷新后选中项丢失的问题，保留原来的键盘导航行为。

**平级协作**适合能分开交付的工作。协调会话分别派单，双方各自负责指定文件，用共享留言板同步进度。观察方只在本次授权范围内跟进搭档的工作。

> 用 $t3-pair peer，Neon 修改列表组件，Astra 在 tests 目录补回归测试，发现行为偏差时带着复现步骤提醒 Neon。

默认搭档为 Neon 和 Astra，实际可用模型以当前 T3 Code 环境为准。可以在请求中明确提供方、模型、分工和可读写范围。

## 安装

需要支持任务委派和会话读取、发送的 T3 Code 环境，以及可用的模型。在 macOS 或 Linux 终端执行以下命令。按需选择使用的宿主，已有同名 Skill 时先核对路径，避免重复安装。

```sh
git clone https://github.com/DASungta/t3-pair.git
cd t3-pair

# Codex
mkdir -p "$HOME/.codex/skills"
if [ ! -e "$HOME/.codex/skills/t3-pair" ] && [ ! -L "$HOME/.codex/skills/t3-pair" ]; then
  ln -s "$PWD" "$HOME/.codex/skills/t3-pair"
fi

# Antigravity CLI
mkdir -p "$HOME/.gemini/antigravity-cli/skills"
if [ ! -e "$HOME/.gemini/antigravity-cli/skills/t3-pair" ] && [ ! -L "$HOME/.gemini/antigravity-cli/skills/t3-pair" ]; then
  ln -s "$PWD" "$HOME/.gemini/antigravity-cli/skills/t3-pair"
fi
```

新建会话后选择 `t3-pair`。两个宿主可以共用这份仓库。在仓库中执行 `git pull --ff-only` 即可更新软链接指向的内容。

## 收尾与边界

- 若首轮核验后才完成关键实现或修复重要问题，交付前可在原授权内追加一次只读增量终审。
- 观察只在当前任务运行期间进行，不保证实时拦截。提醒送达、对方采纳和实际验证分别记录。
- 复核只读由任务指令约束。共享工作区时请明确文件边界，避免传递凭据或无关会话。终审不自动继承写入、会话读取或设备操作权限。

## 规则文件

[入口与模式选择](SKILL.md) · [默认复核](references/reviewer.md) · [平级协作](references/peer.md) · [主动纠偏](references/observer.md) · [增量终审](references/closeout.md)
