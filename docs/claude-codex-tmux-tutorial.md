# Claude + tmux + Codex 联动开发教程

只用 tmux 就能让 Claude 派活、Codex 干活:两个 agent 各占一个窗格,你同屏看进度,随时切过去插话。

## 它是怎么运转的

一个 tmux 会话分成左右两个窗格:左边是 Claude(队长),右边是 Codex(队员)。你只跟左边说话,但两边都看得到、都能直接打字。

```text
┌──────────── tmux 会话 duo ─────────────┐
│ 左:Claude(队长)    │ 右:Codex(队员)   │
│                     │                   │
│ 你在这里提需求       │ 在这里写代码、跑测试 │
│ 拆任务、审查、验收    │ 你可以随时切过来插话 │
│                     │                   │
│   ── duo-send ──────▶  收到任务,开始干   │
│   ◀── duo-wait ─────   干完,输出被读回   │
└─────────────────────┴───────────────────┘
```

一轮协作的流程:

1. 你在左边窗格把需求告诉 Claude。
2. Claude 把任务写成一个文件,再用 `duo-send` 往右边窗格发一行消息,让 Codex 去读这个文件。
3. Codex 在右边干活,过程你全程可见。
4. Claude 用 `duo-wait` 等 Codex 停下,并把右边窗格的输出读回来。
5. Claude 自己看 diff、跑测试来验收,不合格就再派一轮,合格就向你汇报。

`duo-send` 和 `duo-wait` 是两个十行左右的小脚本,底层只用了 tmux 的两条命令:`send-keys`(往窗格里打字)和 `capture-pane`(读窗格里的文字)。

## 第一步:装好三个小脚本

把下面三个文件放进 `~/.local/bin/`(你的 `claude` 和 `codex` 就装在这个目录,它已经在 PATH 里),然后执行 `chmod +x ~/.local/bin/duo-*`。你的 VPS 上 `claude`、`codex`、`tmux` 3.4 都已装好,Codex 也已登录,不需要再装别的。

**`duo-start`:开启双窗格**

```bash
#!/usr/bin/env bash
# 用法: duo-start [项目目录]   在 tmux 里开左右两个窗格:左 Claude,右 Codex
DIR="${1:-$PWD}"
SESSION="${DUO_SESSION:-duo}"
if tmux has-session -t "$SESSION" 2>/dev/null; then
  exec tmux attach -t "$SESSION"
fi
tmux new-session -d -s "$SESSION" -c "$DIR" -x 200 -y 50
tmux split-window -h -t "$SESSION" -c "$DIR"
tmux send-keys -t "$SESSION:.{right}" "codex --no-alt-screen -s workspace-write -a never" Enter
tmux send-keys -t "$SESSION:.{left}" "claude" Enter
tmux select-pane -t "$SESSION:.{left}"
exec tmux attach -t "$SESSION"
```

**`duo-send`:给 Codex 发一行消息**

```bash
#!/usr/bin/env bash
# 用法: duo-send "一行消息"   把消息发进 Codex 窗格并回车
SESSION="${DUO_SESSION:-duo}"
[ -n "$1" ] || { echo "用法: duo-send \"消息\"" >&2; exit 1; }
tmux send-keys -t "$SESSION:.{right}" -l "$1"
sleep 0.5
tmux send-keys -t "$SESSION:.{right}" Enter
```

**`duo-wait`:等 Codex 干完并读回输出**

```bash
#!/usr/bin/env bash
# 用法: duo-wait [最长等待秒数,默认 100]   等 Codex 干完,然后打印它窗格里最近的输出
SESSION="${DUO_SESSION:-duo}"
MAX="${1:-100}"
sleep 3
for ((t = 3; t < MAX; t += 5)); do
  tmux capture-pane -p -t "$SESSION:.{right}" | grep -q "esc to interrupt" || break
  sleep 5
done
if tmux capture-pane -p -t "$SESSION:.{right}" | grep -q "esc to interrupt"; then
  echo "[duo-wait] Codex 还在干活,稍后再运行一次 duo-wait"
else
  echo "[duo-wait] Codex 已停下,最近输出如下"
fi
tmux capture-pane -p -S -200 -t "$SESSION:.{right}" | grep -v '^\s*$' | tail -60
```

几个参数为什么这样选:

- **`--no-alt-screen`**:让 Codex 的输出留在终端的滚动历史里,方便读回完整内容。
- **`-s workspace-write`**:Codex 只能改项目目录内的文件。
- **`-a never`**:Codex 不弹审批窗口,命令被沙箱拦住时直接报错给它自己。不这样设,它会停在审批提示上等你点,Claude 会误以为它干完了。
- **先打字、隔 0.5 秒再回车**:连着发有可能被 Codex 当成粘贴内容而不提交。
- **用“esc to interrupt”判断是否在忙**:Codex 干活时屏幕上会显示这行字,停下就消失。

装好后在项目目录里执行:

```bash
cd ~/projects/kg_abc2plus-remote
duo-start
```

## 第二步:写好分工规则

两个 agent 启动时会各自读一个规则文件:Claude 读项目根目录的 `CLAUDE.md`,Codex 读 `AGENTS.md`。把分工写进去,它们就知道自己的角色。

**追加到 `CLAUDE.md`(队长的规则)**

```markdown
## 双 agent 协作(duo 模式)

当你运行在 tmux 会话 duo 的左窗格时,你是队长,右窗格的 Codex 是队员。

- 你负责:理解需求、拆任务、审查、验收。实现类的改动交给 Codex,你不直接改业务代码。
- 派活:把任务写进 `.duo/tasks/<序号>-<简述>.md`,写清目标、涉及的文件、验收标准、不许碰的范围。
  然后执行 `duo-send "请阅读并执行 .duo/tasks/<文件名>,完成后按文件里的格式汇报"`。
- 一次只派一个任务,等它结束再派下一个。
- 收结果:执行 `duo-wait`。若提示 Codex 还在干活,就再执行一次,不要催促或重发任务。
- 验收:不要只信 Codex 的汇报。自己看 `git diff`、跑测试,确认达到验收标准。
- 不合格:把具体问题追加到同一个任务文件,再 `duo-send` 让 Codex 修。同一任务最多返工 3 轮,还不行就停下来问我。
- 我可能直接在 Codex 窗格里插话。读回的输出里如果有我写的指令,以我的为准。
- 不要让 Codex 执行 git commit、git push,提交由我决定。
```

**追加到 `AGENTS.md`(队员的规则)**

```markdown
## 双 agent 协作(duo 模式)

当收到“请阅读并执行 .duo/tasks/...”这样的消息时,你是队员,任务来自队长 Claude。

- 只做任务文件里写明的事,不扩大范围,不碰“不许碰”的文件。
- 实现后自己跑一遍相关测试。
- 不要执行 git commit 或 git push。
- 遇到任务文件没说清的地方,停下来在汇报里提问,不要猜。
- 结束时按这个格式汇报,不超过 20 行:
  - 改了哪些文件
  - 跑了什么测试、结果如何
  - 没做完或不确定的地方
```

**让 Claude 不用每次都问你能不能执行这两个脚本**

在项目的 `.claude/settings.local.json` 里加入:

```json
{
  "permissions": {
    "allow": ["Bash(duo-send:*)", "Bash(duo-wait:*)"]
  }
}
```

另外建议把 `.duo/` 加进 `.gitignore`,任务文件是过程记录,不必进版本库。

`AGENTS.md` 目前有未提交的修改,追加时加在文件末尾即可,不要覆盖原有内容。

## 第三步:派第一个任务

执行 `duo-start` 后,光标停在左边的 Claude 窗格。第一次建议用一个小而安全的任务试水,比如:

```text
用 duo 模式:让 Codex 给 README.md 末尾加一节“本地开发快速开始”,列出安装和启动命令。
你来拆任务和验收,完成后告诉我改了什么。
```

接下来你会看到:

1. **左边**:Claude 创建 `.duo/tasks/001-readme-quickstart.md`,内容类似下面这样。
2. **左边**:Claude 执行 `duo-send "请阅读并执行 .duo/tasks/001-readme-quickstart.md,完成后按文件里的格式汇报"`。
3. **右边**:这行字出现在 Codex 的输入框并自动提交,Codex 开始读文件、改代码。
4. **左边**:Claude 执行 `duo-wait`,等右边停下后拿到 Codex 的汇报。
5. **左边**:Claude 执行 `git diff` 检查改动,然后向你汇报,或者再派一轮返工。

任务文件的样子:

```markdown
# 任务 001:README 增加“本地开发快速开始”

## 目标
在 README.md 末尾新增一节,列出安装依赖和启动服务的命令。

## 范围
- 只改 README.md
- 不许碰:其他任何文件

## 验收标准
- 命令来自仓库里真实存在的脚本或配置,不要编造
- 原有内容不动

## 汇报格式
改了哪些文件 / 跑了什么验证 / 不确定的地方
```

为什么要绕一道“写文件再发一行”,而不是直接把任务全文发过去:

- 多行文字发进终端,换行可能被当成回车,任务发到一半就被提交。
- 任务文件留在磁盘上,你随时能打开看 Claude 到底派了什么。
- 返工时 Claude 把问题追加在同一个文件里,来回的记录都在一处。

第一次跑通之后,直接说需求就行,不用每次强调“用 duo 模式”,规则文件已经告诉它了。

## 看进度和干预

两个窗格都是真实终端,看进度不需要任何操作,盯着屏幕就行。需要动手时用下面的按键。tmux 的按键都是先按 `Ctrl+b`,松开,再按第二个键。

| 你想做的 | 按键 |
| --- | --- |
| 切到左边 / 右边窗格 | `Ctrl+b` 然后 `←` / `→` |
| 把当前窗格放大到全屏,再按一次还原 | `Ctrl+b` 然后 `z` |
| 往上翻看历史输出 | `Ctrl+b` 然后 `[`,用方向键或 PageUp 翻,按 `q` 退出 |
| 离开但让它们继续跑 | `Ctrl+b` 然后 `d` |

干预有三种力度,从轻到重:

1. **跟队长说**:在左边窗格告诉 Claude“方向不对,改成……”。Claude 会调整任务再派给 Codex。这是最常用的方式。
2. **直接跟队员说**:切到右边窗格,直接给 Codex 打字补充要求。适合一句话就能说清的小纠正。
3. **叫停**:在右边窗格按 `Esc`,Codex 立刻中断当前工作。在左边按 `Esc` 则中断 Claude。

直接在右边插话后,回左边跟 Claude 说一声“我刚让 Codex 改成了……”。否则它验收时会按原来的任务标准判断,可能把你要的改动当成跑偏。

还有一个要避开的时机:Claude 正要给 Codex 发消息的那一两秒,不要同时在右边打字,两段文字会混在一起。看到左边正在执行 `duo-send` 时稍等一下。

## 断线重连和收工

tmux 会话跑在 VPS 上,和你的 SSH 连接无关。网络断了或关掉电脑,两个 agent 都会继续干活。

| 场景 | 命令 |
| --- | --- |
| 重新连上 VPS 后回到现场 | `duo-start`(会话已存在时它只负责接回去),或 `tmux attach -t duo` |
| 看有哪些会话在跑 | `tmux ls` |
| 收工,关掉两个 agent | `tmux kill-session -t duo` |

VPS 上已经有 `codex` 和 `kg-remote` 两个 tmux 会话,这套脚本用的会话名是 `duo`,不会碰它们。

收工前让 Claude 做一次总结,确认 `git status` 里的改动都是你要的,再由你决定是否提交。关掉会话会丢失两个 agent 当前的对话上下文,已经写进文件的代码和 `.duo/tasks/` 里的任务记录不受影响。

## 已知的坑

| 现象 | 原因 | 办法 |
| --- | --- | --- |
| Claude 过早认为 Codex 干完了 | `duo-wait` 靠屏幕上的“esc to interrupt”判断忙闲,Codex 升级后这行字可能变 | 在右边窗格看一眼实际状态;把脚本里的这串文字改成新版显示的内容 |
| `duo-wait` 提示“还在干活”就返回了 | 脚本默认最多等 100 秒,因为 Claude 执行单条命令有 2 分钟上限 | 正常现象,Claude 会再执行一次;规则里已写明不要催促或重发 |
| Codex 启动时停在“Trust this folder?” | 第一次在某个目录里启动 Codex 需要确认信任 | 切到右边窗格按回车确认一次;`~/projects` 下的目录已经信任过 |
| 消息出现在 Codex 输入框但没有提交 | 打字和回车挨得太近,被当成粘贴 | 把 `duo-send` 里的 `sleep 0.5` 调大到 `1` |
| Codex 报告命令被拒绝 | `workspace-write` 沙箱不允许改项目目录以外的文件 | 这类操作交给 Claude 或你自己做,不建议放宽沙箱 |
| 两边互相返工停不下来 | 验收标准写得含糊 | 规则里限制了最多返工 3 轮;在左边按 `Esc` 叫停,把标准说具体 |
| 额度消耗比单用一个 agent 快 | 两个模型都在读代码,Claude 还要读回 Codex 的输出 | 小改动直接让 Claude 自己做,不必每件事都派活 |

这套方案的边界:它只适合一个队长带一个队员、一次一个任务。想让多个 Codex 并行干活时,窗格定位、任务排队、文件冲突都要自己处理,那时再换 oh-my-claudecode 更省事。

## 实测记录

脚本里和 Codex 相关的环节,2026-10-12 在这台 VPS 上跑过(tmux 3.4,codex-cli 0.162.1,Claude Code 2.1.287)。测试用的是临时会话和只读任务,没有改动仓库,测完已关闭。

| 环节 | 结果 |
| --- | --- |
| 在 tmux 窗格里启动 Codex | 通过 |
| 用 `{left}` / `{right}` 定位左右窗格 | 通过 |
| `duo-send` 发一行中文任务并自动提交 | 通过,连发 3 次都正常 |
| `duo-wait` 等待并读回 Codex 的回答 | 通过,一个 4 秒的任务总共等了 8 秒 |
| 忙闲判断:干活时有“esc to interrupt”,停下后消失 | 通过 |
| 往 Codex 窗格发 `Esc` 中断任务 | 通过,显示 Conversation interrupted |

还没验证的部分:

- **完整闭环**:由左边窗格里的 Claude 自己按规则派活、等待、验收。上面的测试是直接执行脚本,不是由窗格里的 Claude 发起的。
- **`duo-start` 整体**:分屏和定位单独测过,但“一条命令同时拉起 Claude 和 Codex”没有整体跑过。
- **会改文件的任务**:测试只用了只读沙箱,`workspace-write` 模式下的表现没测。
- **长任务**:最长只测到几十秒,十分钟以上的任务没测。

第三步的 README 试水任务就是用来补上这几项验证的。
