# 安装说明

## 方式一：装进 WorkBuddy（推荐）

1. 下载并解压 `idea-to-prompt.zip`。
2. 把解压出的整个 `idea-to-prompt` 文件夹，放进用户级技能目录：
   - Windows：`C:\Users\你的用户名\.workbuddy\skills\idea-to-prompt\`
   - macOS / Linux：`~/.workbuddy/skills/idea-to-prompt/`
3. 确认目录里有 `SKILL.md`、`prompt.txt`、`prompt-with-notes.md`。
4. 新开一个对话，说「用从模糊想法到高质量提示词」或「当老师，先对齐」即可。

## 方式二：当普通提示词用（任何 AI）

1. 打开 `prompt.txt`，全选复制。
2. 作为新对话的第一条消息发出。
3. 在最后一行【本次想法】下面写你的想法，或直接贴材料。
4. 注意：第四块讲 WorkBuddy 的技能 / 专家 / 连接器，其他 AI 没有这些资源，可忽略。

## 生效自检

装好后发一句：「帮我弄个表」。

正确表现：它先复述理解、最多问 3 个带选项的问题、不直接出成果、结尾附自检行。

若它直接开干，说明没生效：WorkBuddy 里重说一次触发语；普通 AI 则把 `prompt.txt` 全文重发一次。

## 想改规则

只改指定部分，把改后的文字发给它，说「只改这一处，其余原样保留」。不要重写全文。
