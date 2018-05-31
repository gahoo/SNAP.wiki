# Task
与任务管理相关的子命令。有一些共同的参数用于筛选出符合要求的任务，包括：
- project：项目ID
- id：任务ID，支持筛选或操作多个任务
- shell：支持脚本路径任意字符的模糊查询，包括文件名和目录
- status：任务状态，包括`created`、`pending`、`waiting`、`running`、`stopped`、`failed`、`finished`、`cleaned`
- app：任务所属App名称，支持筛选多个App
- module：任务所属模块名称，支持筛选多个模块
- yes：自动确认对任务的操作

`restart`、`retry`、`redo`、`stop`、`clean`、`submit`操作逻辑是相同的，都是依据上面列出来的参数筛选出符合要求的任务，然后执行相应的操作。任务状态`status`的相互转变是有限制的，例如不能`retry`一个处于`finished`状态的任务，只能`redo`；而处于`failed`状态的任务只能`retry`不能`redo`。只有`submit`命令是无视状态的，仅限调试使用，否则会导致严重问题。

| 命令 | 初始状态 | 目标状态 |
| ---- | -------- | -------- |
| restart | stopped | waiting |
| retry | failed | pending |
| redo | finished cleaned | pending |
| stop | pending waiting running | stopped |
| clean | stopped finished failed | cleaned |
| submit | 任意 | pending |
| kill | waiting running | failed |
| sync | 任意 | 更新至最新 |

![status transition](status_transition.png)

## list
列出符合要求的任务。该子命令特有的参数主要与文件映射的筛选有关，包括：
- source：本地输入输出文件路径，支持模糊查询
- destination：阿里上输入输出文件路径，支持模糊查询
- is_write：是输出文件
- is_not_write：不是输出文件
- is_immediate：是中间文件，即同时是输出也是输入文件
- is_not_immediate：不是中间文件，即只是输出或输入文件中的一种
- fuzzy：是否模糊匹配source或destination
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
- size：配合`mappings`参数使用，显示每个mapping的大小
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
snap task show -p BYHKTW00320170-test -id 2 -mappings -size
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
- docker_image：容器镜像
- disk_type：磁盘类型
- disk_size：磁盘大小，单位是G
- debug/no-debug：是否开启容器内调试功能，默认关闭
- benchmark/no-benchmark：是否开启性能记录，默认开启。`profile`子命令依赖于此
- state：任务状态，不建议直接修改。仅测试时使用
- mappings：映射关系的修改，输入为mapping id。修改后会直接覆盖任务原有的映射关系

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

# 修改映射关系，需要指定mapping_id，支持多个
snap task update -p BYHKTW00320170-test -id 2 -mappings 54 55
```

## 任务操作
`restart`、`retry`、`redo`、`stop`、`clean`、`submit`、`kill`、`sync`操作逻辑是相同的，都是对符合要求的任务执行相应的操作。当批量操作时，可以用`-yes`参数自动确认。其中`kill`本质上是先`stop`然后再`clean`，最终状态是`failed`。`sync`则是同步单个任务的状态，而不会影响到其他任务。建议使用这些子命令控制任务的状态，尽量避免使用`update`和`submit`此类直接修改任务状态的命令。永远不要使用阿里官方的bcs工具来删除已经提交上去的任务。如果报错，说明不支持目前的任务状态不支持此命令，参考前面的状态转换图表确定当前状态支持的命令。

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

# 同步任务15的状态
# snap task sync -p BYHKTW00320170-test -id 15

# 杀掉所有运行和等待中的任务
# snap task kill -p BYHKTW00320170-test -status running waiting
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

## profile
查看任务内部各进程资源消耗状况。执行命令后，在浏览器中输入相应的IP和端口号即可查看。当采集数据点较多的时候，由于传输数据较多，绘图速度会受影响。
上方的`Filter Rows`可用于筛选出指定的数据，减少绘图量。例如可以选出cpu消耗大于10%的进程。

```bash
# 查看单个任务的资源消耗
snap task profile -proj A107 -id 52

# 查看App ReadsRandomInGene对应所有任务的资源消耗
snap task profile -proj A107 -app ReadsRandomInGene
```

### overview
查看任务整体的资源消耗，主要包括CPU、内存、磁盘三个方面的消耗。CPU和内存都以百分比形式展示，磁盘消耗的单位有误，应乘1000。
![profile.overview](profile.overview.png)

### detail
查看具体每个进程在各时间段的资源消耗情况。以此实现有针对性的优化。
- X-axis：x轴映射的数据，默认为时间
- Y-axis：y轴映射的数据，默认为%CPU
- Size：点大小映射的数据
- Type：散点图或箱线图
- Mode：`marker`即点，`line`即线

![profile.detail](profile.detail.png)

几种常见的查看方式：
![profile.detail.scatter1](profile.detail.scatter1.png)
![profile.detail.scatter1](profile.detail.scatter2.png)
![profile.detail.box1](profile.detail.box1.png)
