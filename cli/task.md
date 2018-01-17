# Task
与任务管理相关的子命令。有一些共同的参数用于筛选出符合要求的任务，包括：
- project：项目ID
- id：任务ID，支持筛选或操作多个任务
- shell：支持脚本路径任意字符的模糊查询，包括文件名和目录
- status：任务状态，包括`created`、`pending`、`waiting`、`running`、`stopped`、`failed`、`finished`、`cleaned`
- app：任务所属App名称
- module：任务所属模块名称
- yes：自动确认对任务的操作

`restart`、`retry`、`redo`、`stop`、`clean`、`submit`操作逻辑是相同的，都是依据上面列出来的参数筛选出符合要求的任务，然后执行相应的操作。任务状态`status`的相互转变是有限制的，例如不能`retry`一个处于`finished`状态的任务，只能`redo`；而处于`failed`状态的任务只能`retry`不能`redo`。只有`submit`命令是无视状态的，仅限调试使用，否则会导致严重问题。

| 命令 | 初始状态 | 目标状态 |
| ---- | -------- | -------- |
| restart | stopped | waiting |
| retry | failed | pending |
| redo | finished | pending |
| stop | pending waiting running | stopped |
| clean | stopped finished failed | cleaned |
| submit | 任意 | pending |

![status transition](status_transition.png)

## list
列出符合符合要求的任务。该子命令特有的参数主要与文件映射的筛选有关，包括：
- source：本地输入输出文件路径，支持模糊查询
- destination：阿里上输入输出文件路径，支持模糊查询
- is_write：是输出文件
- is_not_write：不是输出文件
- is_immediate：是中间文件，即同时是输出也是输入文件
- is_not_immediate：不是中间文件，即只是输出或输入文件中的一种
- cost：输出每个任务的成本，需要先调用`bcs cost`子命令加`-bill`参数对账

这些参数可以方便地筛选出与某些文件相关的任务。

[![asciicast](https://asciinema.org/a/iY1MhmC0xd0nGJSeabGOmGjv9.png)](https://asciinema.org/a/iY1MhmC0xd0nGJSeabGOmGjv9)

```bash
# 列出所有任务，任务数量多的时候尽量避免
snap task list -p BYHKTW00320170-test
# 列出任务ID为2和3的任务
snap task list -p BYHKTW00320170-test -id 2 3
# 列出状态为failed的任务
snap task list -p BYHKTW00320170-test -status failed
# 列出App名为cat的任务
snap task list -p BYHKTW00320170-test -app cat
# 列出模块名为Filter的任务
snap task list -p BYHKTW00320170-test -module Filter
# 列出Filter模块中状态为pending的任务
snap task list -p BYHKTW00320170-test -module Filter -status pending
# 列出脚本路径中包含样品名“NB_A”的任务
snap task list -p BYHKTW00320170-test -shell NB_A

# 列出与LineSummary.xls文件有关的任务
snap task list -p BYHKTW00320170-test -source LineSummary.xls
# 列出输出LineSummary.xls文件的任务
snap task list -p BYHKTW00320170-test -source LineSummary.xls -is_write
# 列出输入LineSummary.xls文件的任务
snap task list -p BYHKTW00320170-test -source LineSummary.xls -is_not_write
# 列出输出LineSummary.xls文件且文件有被其他任务读入的任务
snap task list -p BYHKTW00320170-test -source LineSummary.xls -is_write -is_immediate
# 列出Filter模块中每个任务的开销，需要先对账
snap task list -p BYHKTW00320170-test -module Filter -cost
```
