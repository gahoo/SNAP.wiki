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
