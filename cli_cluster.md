# Cluster
与集群管理相关的子命令。共同的参数较少，只有
- project：项目ID
- id：集群ID

除`bind`外，通常只需指定任意一个即可。此命令创建的集群均在VPC网络环境下，因此`bcs.`实例将无法使用。

[![asciicast](https://asciinema.org/a/wsP0D6hUF6CbSPfNswbvLCveS.png)](https://asciinema.org/a/wsP0D6hUF6CbSPfNswbvLCveS)

## create
为项目创建新集群。唯一必填参数为`project`，其他参数均有默认值。
- project：创建的集群会自动与项目关联
- image：集群默认的虚拟机镜像，默认为img-ubuntu
- instance：集群包含的实例，多个用空格分开。若不指定将使用项目任务用到的所有实例。
- counts：每个实例的数量，个数需与`instance`一致且一一对应。不指定则默认初始均为0。
- price_limit：每个实例的价格限制，个数需与`instance`一致且一一对应。不指定则用数据库中的实例价格乘以项目定义的折扣算出。
- disk_type：磁盘类型，所有实例一致。默认为系统盘，高效云盘。
- disk_size：磁盘大小，所有实例一致。默认为40G
- mount_point：数据盘的挂载点，默认为项目工作路径。
- vpc_id：虚拟网络ID，默认为snap预设值
- vpc_cidr_block：无类别域间路由网段，默认为snap预设值

```bash
# 依据项目自动创建集群
snap cluster create -proj Deno
# 创建只有ecs.sn1.medium、ecs.sn1.large实例的集群
snap cluster create -proj Deno -instance ecs.sn1.large ecs.sn1.medium
# 创建只有ecs.sn1.medium、ecs.sn1.large实例的集群，并设置初始实例数量
snap cluster create -proj Deno -instance ecs.sn1.large ecs.sn1.medium -counts 0 1
# 创建时设置集群磁盘信息
snap cluster create -proj Deno -disk_type Data.cloud_ssd -disk_size 60 -mount_point /data/
```

## bind
绑定已存在的集群。

```bash
snap cluster bind -p Deno -id cls-vlm58k1005m3ta4s21c000
```

## list
查看现有集群。

```bash
# 查看指定项目相关活动集群
snap cluster list -p Deno
# 查看当前所有活动中的集群
snap cluster list
```
## scale
手动调整集群实例数量。若项目`auto_cluster`参数为True，集群内实例数量会依据任务运行情况自动调整。

```bash
# 调整指定项目某类实例数量
snap cluster scale -p Deno -instance ecs.sn1.large -counts 1
# 同时调整指定项目多种实例数量
snap cluster scale -p Deno -instance ecs.sn1.large ecs.sn1.medium -counts 1 0
```

## bid
修改集群内实例竞价。
```bash
# 调整实例竞价
snap cluster bid -proj Deno -instance ecs.sn1.medium -price_limit 0.18 -strategy SpotWithPriceLimit
# 调整实例竞价为自动出价
snap cluster bid -proj Deno -instance ecs.sn1.medium -strategy SpotAsPriceGo
# 同时修改多个实例出价
snap cluster bid -proj Deno -instance ecs.sn1.medium ecs.sn2.xlarge -price_limit 0.09 0.48
```

## delete
删除集群。项目执行完毕后，切记要将集群删除。

```bash
# 删除项目当前绑定集群
snap cluster delete -p Deno
# 根据id删除集群
snap cluster delete -id cls-vlm58k1005m3ta4s21c001 cls-vlm58k1005m3ta4s21c002 cls-vlm58k1005m3ta4s21c003
```

## log
查询集群日志

```bash
# 查询集群操作日志
snap cluster log -p Deno
# 根据id查询
snap cluster log -id cls-vlm58k1005m3ta4s21c001
```

