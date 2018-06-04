# quick-start

## 编写项目配置文件
1. 已在阿里上的数据，可以直接使用`oss://`开头的路径。注意，目前下机数据请按`oss://igenecode-bcs/clean/合同号-启动号/样品名/`这样的规范放置，以达到统一管理与备份的目的。
2. 绝大多数App已不需要手动指定CPU和内存消耗
3. 重复的参数可以利用引用来简化
4. 不需要跑的部分可以用#注释起来

## 生成项目脚本及数据库
```bash
snap pipe build -pipe_path /home/liumingyue/pipeline/lncRNA/PIPE_lncRNA -param ./parameter.conf -overwrite
```

## 上传数据和脚本
```bash
snap mapping list -p 198 -is_not_write -is_not_immediate -skip_existed # 查看还有哪些需要上传的文件
snap mapping sync -p 198 -is_not_write -is_not_immediate # 上传文件, 包括脚本, oss上存在即不会重新上传
#snap mapping sync -p 198 -is_not_write -is_not_immediate -overwite # 强制覆盖上传，覆盖需要谨慎
snap mapping sync -p 198 -name sh -overwrite # 脚本有更改, 强制覆盖上传脚本
snap mapping sync -p 198 -source parameter.conf -fuzzy -overwrite # 模糊匹配parameter.conf全名, 有更改强制重新上传

# 也可以使用以下预先写好的脚本
#sh uploadScript2OSS.sh # 上传脚本
#sh uploadData2OSS.sh # 上传数据
```

## 检查依赖关系是否正确
```bash
snap task cyto -pro 198 # 检查整个项目，默认节点代表app
snap task cyto -pro 198 -mode module ## 查看模块之前的依赖关系
snap task cyto -pro 198 -mode app -module NovelTr_Cuffcompare ## 查看NovelTr_Cuffcompare模块APP的依赖关系
```

## 挑选合适的任务实例
```bash
bash change2cheap_instance.sh 198 # 更换为便宜，但有可能会被收回或需要等待低价的`ecs.`竞价实例
bash change2stable_instance.sh 198 # 更换为靠谱，但价格小贵的`bcs.`实例，适合紧急项目使用
#snap task update -p 198 -app ReadsRandomInGene bamSort_picard -instance ecs.sn2.medium # 手动修改部分app实例
```

## 创建集群
```bash
snap cluster create -p 198 # 自动为项目选择合适的实例创建集群并与项目绑定
snap cluster create -p 198 -instance ecs.sn1.large ecs.sn1.medium # 手动为集群选择实例，建议不要将运行时间长（>2h）或较为特殊的任务放在集群中
#snap cluster bind -p 198 -id cls-vlmtl84fu5l58vte25q00h # 绑定已经存在的集群
# 手动设置集群, 如果有需要的话
#snap bcs update -p 198 -no_auto_scale # 关闭自动调整实例数量的功能
#snap cluster scale -p 198 -instance ecs.sn1.large ecs.sn1.medium -counts 8 3 # 手动设置实例数量
```

## 添加至计划任务
```bash
snap bcs cron -p 198 -add # 将项目添加至计划任务即可执行项目
```

## 查看项目进度
```bash
snap bcs stat # 不加任何参数，显示所有项目的进度
snap bcs stat -p 198 # 查看指定项目的进度
```

## 查看任务状态
```bash
snap task list -p 198 # 查看所有任务状态
snap task list -p 198 -module Filter_rRNA #查看Filter_rRNA模块全部任务的状态
snap task list -p 198 -status failed #查看失败的任务
```

## 查找与修正错误
```bash
snap task debug -p 198 -id 2 # 查看任务2的日志
snap task debug -p 198 -id 2 -no-cache # 刷新任务2的日志
snap task profile -p 198 -id 2 # 查看任务2的资源消耗，若因资源不足导致的错误可从此看出

cat /path/to/project/snap.log # 查看项目执行日志，输入文件不存在等错误信息会在此记录。
snap mapping list -p 198 -t 2 # 查看任务2的mapping, 可以看出任务是否因为缺文件出错，红色为不存在。
snap mapping update -p 198 -id 10 -name APP_PATH1 # 将mapping id 为10的name 更新为APP_PATH1, 其他保持不变，当mapping有误时可以用此方法修改
snap mapping add -p 198 -name a -source b -destination c -is_write/-is_not_write -is_immediate/-is_not_immediate -is_required/-is_not_required -destination d #添加新的mapping
snap task update -p 198 -id 2 -state failed #更新任务状态为failed，应尽量避免此类操作。应使用task kill、redo之类等操作。
snap task kill -p 198 -id 2 # 如果发现任务2有错但是状态已经为running或者waiting, 可以先将任务kill, 再retry。
snap task retry -p 198 -id 2 # 重投任务2, 前提是任务2状态为failed
snap task redo -p 198 -id 2 # 重投任务2, 前提是任务2状态为finished
```

## 项目信息统计
```bash
# size参数统计项目存储大小，当文件数量多时速度会较慢
snap bcs stat -size

# 导入成本消耗详单，并按模块统计开销
snap bcs cost -p 198 -bill /home/lijiaping/costs/

# 按App统计开销
snap bcs cost -p 198 -mode app

# 统计项目总成本，需要先导入详单
snap bcs stat -p 198 -cost

# 将存储成本一起统计
snap bcs stat -p 198 -size -cost

# 查看项目执行时间gantt图
snap bcs gantt
```

## 删除计划任务
```bash
snap bcs cron -p 198 -delete
```

## 删除集群
```bash
snap cluster delete -p 198
```

## 数据交付
```bash
bash oss_upload.sh
```

## 清理临时文件
```bash
bash oss_remove.sh # 删除大于1G的fq.gz和bam文件
```

## 清理残留任务与文件
当项目执行完毕后，可能会有僵尸任务和中间文件残留。僵尸任务太多会影响其他项目的执行，中间临时文件会导致不必要的成本开销，务必及时清理掉。
```bash
snap bcs clean -p 198 # 只清理中间文件和僵尸任务
snap bcs clean -p 198 -all_files # 清理所有输出文件
```
