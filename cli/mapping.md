# Mapping
与文件映射相关的子命令。有一些共同的参数用于筛选出符合要求的任务，包括：
- project：项目ID
- id：映射ID，支持筛选或操作多个映射
- name: 映射名，必须完整匹配
- source：本地或容器内的文件路径
- destination：阿里OSS上的文件路径
- is\_write / is\_not\_write：是否为输出文件
- is\_immediate / is\_not\_immediate：是否为中间文件
- is\_required / is\_not\_required：是否为必须文件
- yes：自动确认对映射的操作
- fuzzy：模糊搜索source和destination

## list
列出符合条件的映射关系。该子命令特有的参数主要与任务的筛选有关，包括：
- task：任务ID，支持筛选或操作多个任务
- shell：支持脚本路径任意字符的模糊查询，包括文件名和目录
- status：任务状态，包括`created`、`pending`、`waiting`、`running`、`stopped`、`failed`、`finished`、`cleaned`
- app：任务所属App名称
- module：任务所属模块名称
- size：列出映射的大小
- sort：按指定列排序，支持id name source destination size

这些参数可以方便地筛选出与指定任务相关的映射。

[![asciicast](https://asciinema.org/a/mpLPjNXfd7rDYz4ggqRn7M4Fc.png)](https://asciinema.org/a/mpLPjNXfd7rDYz4ggqRn7M4Fc)

```bash
snap mapping list -h
# 列出所有映射
snap mapping list -p 170
# 列出映射ID为2和3的任务
snap mapping list -p 170 -id 2 3
# 列出名字为line_stat的映射
snap mapping list -p 170 -name line_stat
# 列出名字为line_stat的只读映射
snap mapping list -p 170 -name line_stat -is_not_write
# 列出source中包含NB_A样品的输出映射
snap mapping list -p 170 -source NB_A -is_write
# 使用-fuzzy模糊查询
snap mapping list -p 170 -source NB_A -is_write -fuzzy

# 列出任务2的所有映射
snap mapping list -p 170 -task 2
# 同时列出每个映射的文件大小
snap mapping list -p 170 -task 2 -size
# 列出脚本文件名包含wc_NB_A的映射
snap mapping list -p 170 -shell wc_NB_A
# 列出app wc的所有映射
snap mapping list -p 170 -app wc
# 列出模块Pack的所有映射
snap mapping list -p 170 -module Pack
# 按名称排序
snap mapping list -p 170 -module Pack -sort name
# 列出所有失败任务的所有映射
snap task list -p 170 -status failed
snap mapping list -p 170 -status failed
```

## show
查看符合要求的映射详细信息，筛选方式与list类似。其他参数包括：
- size：查看映射的大小
- tasks：查看映射对应的任务列表

[![asciicast](https://asciinema.org/a/MJzNLIINuWGlrMelzE14vpwj9.png)](https://asciinema.org/a/MJzNLIINuWGlrMelzE14vpwj9)

```bash
snap mapping show -h
# 列出ID为2的文件映射
snap mapping show -p 170 -id 2
# 列出文件大小
snap mapping show -p 170 -id 2 -size
# 列出对应任务列表
snap mapping show -p 170 -id 2 -tasks
# 列出名字为line_stat的只读映射
snap mapping show -p 170 -name line_stat -is_not_write
```

## add
添加新的自定义映射关系
