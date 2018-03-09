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
列出符合要求的任务。该子命令特有的参数主要与文件映射的筛选有关，包括：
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

## show
查看符合要求的任务详细信息，筛选方式与前述一致，但推荐先用`list`筛选再根据id一个个任务查看。可以查看的内容除了基础的实例信息外，还包括：
- jobs：阿里上的的作业（job），一个任务（task）可能会有多个job
- instance：需配合`jobs`参数使用，添加每次作业的实例信息
- mappings：文件映射关系表，包括容器内/本地与OSS上文件的对应关系，以及是否输出文件和是否中间文件的信息。OSS上的文件用颜色说明是否存在，绿色为存在，红色为不存在
- depends：任务的依赖关系，即当前任务被哪些任务依赖，又依赖于哪些任务
- script：任务的脚本内容

[![asciicast](https://asciinema.org/a/W2vTNAiIyANAGHcOXMWmgM6y7.png)](https://asciinema.org/a/W2vTNAiIyANAGHcOXMWmgM6y7)

```bash
snap task show -h
# 查看任务ID为2、3的任务详情
snap task show -p BYHKTW00320170-test -id 2 3
# 查看任务ID为2的任务在阿里云上的作业
snap task show -p BYHKTW00320170-test -id 2 -jobs
# 查看每个作业所使用的实例信息
snap task show -p BYHKTW00320170-test -id 2 -jobs -instance
# 查看任务的文件映射关系
snap task show -p BYHKTW00320170-test -id 2 -mappings
# 查看任务的依赖关系
snap task show -p BYHKTW00320170-test -id 2 -depends
# 查看任务的脚本内容
snap task show -p BYHKTW00320170-test -id 2 -script
# 查看任务的所有信息
snap task show -p BYHKTW00320170-test -id 2 -script -depends -mappings -jobs -instance
```

## debug
查看符合要求的任务日志等可以帮助debug的信息，如stdout、stderr、bcs结果与错误信息。当stdout或stderr文件太大时，只会输出文件末尾的信息。有以下参数可用：
- json：显示bcs作业的json描述
- job：当一个任务跑了多个作业时，默认只显示最后一个作业的结果。该参数通过指定作业ID来显示对应作业的结果。
- no-cache：为节约带宽提高速度，默认会将查询过的作业日志缓存在本地。当任务还未运行结束时，有可能获取到的不是最新的日志。通过指定该参数可以强制刷新本地的缓存。

[![asciicast](https://asciinema.org/a/a77qeseLD8Re5CQIrJarK1n9r.png)](https://asciinema.org/a/a77qeseLD8Re5CQIrJarK1n9r)

```bash
# 查看任务15的作业信息以及脚本内容
snap task show -p BYHKTW00320170-test -id 15 -jobs -script

# 查看任务15的日志信息
snap task debug -p BYHKTW00320170-test -id 15

# 刷新任务15的日志信息
snap task debug -p BYHKTW00320170-test -id 15 -no-cache

# 查看任务15指定作业的日志信息
snap task debug -p BYHKTW00320170-test -id 15 -job job-000000005A54818500004A87000D2C35
# 由于作业job-000000005A54818500004A87000D2C35在阿里上已经被清除，所以某些信息查询不到，出现404错误属于正常现象

# 查看任务15的日志信息以及bcs作业的json描述
snap task debug -p BYHKTW00320170-test -id 15 -json|less

# 查看任务2的日志信息
snap task debug -p BYHKTW00320170-test -id 2
# 错误提示bcs.a2.large实例不支持cloud_efficiency磁盘类型
```

## update
修改任务的信息。可以修改的内容包括：
- instance：实例类型
- cpu：CPU核数
- mem：内存大小
- disk_type：磁盘类型
- disk_size：磁盘大小，单位是G
- state：任务状态，不建议直接修改。仅测试时使用
- mappings：映射关系的增删改

[![asciicast](https://asciinema.org/a/k0f9Jrz5smjJylbiqtN6e2JeG.png)](https://asciinema.org/a/k0f9Jrz5smjJylbiqtN6e2JeG)

```bash
# 修改实例类型
snap task update -p BYHKTW00320170-test -id 2 -instance bcs.a2.xlarge

# 修改CPU和内存
snap task update -p BYHKTW00320170-test -id 2 -cpu 2 -mem 0.5

# 清除磁盘类型的设置，修改磁盘占用为10G
snap task update -p BYHKTW00320170-test -id 2 -disk_type None -disk_size 10

# 修改任务状态，除了调试不建议使用
# snap task update -p BYHKTW00320170-test -id 2 -state finished

# 修改映射关系，支持同时处理多个，空格隔开
# 格式为mapping_id,name,source,destination,is_write,is_immediate

# 增加映射关系，不加mapping_id即添加
snap task update -p BYHKTW00320170-test -id 2 -mappings ,test,/home/lijiaping/snap_test/result/process/Filter/test,oss://igenecode-bcs/project/BYHKTW00320170-test/process/Filter/test,True,True

# 修改映射关系，需要指定mapping_id
snap task update -p BYHKTW00320170-test -id 2 -mappings 54,new,/home/lijiaping/snap_test/result/process/Filter/test,oss://igenecode-bcs/project/BYHKTW00320170-test/process/Filter/test,True,False

# 删除映射关系，需要指定mapping_id，然后name、source、destination中的任意一个为空
snap task update -p BYHKTW00320170-test -id 2 -mappings 54,,,,,
```

## 任务操作
`restart`、`retry`、`redo`、`stop`、`clean`、`submit`操作逻辑是相同的，都是对符合要求的任务执行相应的操作。当批量操作时，可以用`-yes`参数自动确认。

[![asciicast](https://asciinema.org/a/VXZ1sHW15LlTNutqhOHjqDtmN.png)](https://asciinema.org/a/VXZ1sHW15LlTNutqhOHjqDtmN)

```bash
# 查看失败的任务
snap task list -p BYHKTW00320170-test -status failed
# 失败后会自动重试，但3次失败就停止重试，需要人工干预

# 查看任务2失败的原因
snap task debug -p BYHKTW00320170-test -id 2
# bcs.a2.large实例不支持cloud_efficiency磁盘类型

# 查看任务2详细信息
snap task show -p BYHKTW00320170-test -id 2 -jobs

# 修改磁盘类型，改用默认设置
snap task update -p BYHKTW00320170-test -id 2 -disk_type None

# 重试修正设置后的任务
snap task retry -p BYHKTW00320170-test -id 2
snap task list -p BYHKTW00320170-test -id 2

# 停止任务2的执行
snap task stop -p BYHKTW00320170-test -id 2
snap task list -p BYHKTW00320170-test -id 2

# 重启任务2的执行
snap task restart -p BYHKTW00320170-test -id 2
snap task list -p BYHKTW00320170-test -id 2


# 重做已完成的任务
# 查看任务11的依赖关系
snap task show -p BYHKTW00320170-test -id 11 -depends
# 重新执行已完成的任务11
snap task redo -p BYHKTW00320170-test -id 11
# 依赖于任务11的任务15状态变为pending，即依赖关系链会自动更新
snap task show -p BYHKTW00320170-test -id 11 -depends

# 清理模块Pack中stopped，finished，failed的任务及其相关文件
snap task clean -p BYHKTW00320170-test -module Pack
# 涉及多个任务时会列出id以供确认
snap task list -p BYHKTW00320170-test -id 12 13 14 16 17 18
# 加-yes参数可以自动确认
# snap task clean -p BYHKTW00320170-test -module Pack -yes

# 无视任务15的pending状态，直接提交
# snap task submit -p BYHKTW00320170-test -id 15
```

## cyto
以网络图展示所选任务间的依赖关系以及项目执行进度。执行命令后，在浏览器中输入相应的IP和端口号即可查看。
- mode：节点代表什么，有module，app，task三个层级
- layout：网络布局，可选项有cose, cose-bilkent, breadthfirst, dagre, klay, circle, random, grid, concentric等cytoscape.js支持的layout。默认为`breadthfirst`，app层级推荐`cose-bilkent`、`klay`。`cose-bilkent`针对有`compound`网络图有优化；`klay`是专为流程图设计的布局。
- compound：是否将同属一个app的task，同属一个module的app分组展示。选项有all、module、app、none
- size：将节点大小的映射，默认为运行时间，可选项还有cpu、内存、数据量。即elapsed, cpu, mem, data

```bash
snap task cyto -h
# 显示整个项目的任务依赖关系与进度
snap task cyto -proj BYHKTW00320170-test

# 修改默认端口为8080
snap task cyto -proj BYHKTW00320170-test -port 8080
```
![cyto.all](cyto.all.png)
```bash
# 采用klay布局，以app层级展示整个项目的任务
snap task cyto -proj BYHKTW00320170-test -mode app -layout klay
```
![cyto.app.klay](cyto.app.klay.png)
```bash
# 节点不按模块分组
snap task cyto -proj BYHKTW00320170-test -mode app -layout klay -compound none
```
![cyto.app.klay.no-compound](cyto.app.klay.no-compound.png)
```bash
# 显示模块Pack的依赖关系，同时将节点大小映射为数据量
snap task cyto -proj BYHKTW00320170-test -module Pack -size data
```
![cyto.Pack.data](cyto.Pack.data.png)
```bash
# 显示与样品NB_A相关的任务依赖关系
snap task cyto -proj BYHKTW00320170-test -shell NB_A
```
![cyto.shell.NB_A](cyto.shell.NB_A.png)

## attach
进入开启了`debug_mode`的任务中进行交互式的调试与测试，任务必须处于`running`状态。

```bash
snap task attach -h

# 进入任务1中进行调试
snap task attach -p 170 -t 1
```
