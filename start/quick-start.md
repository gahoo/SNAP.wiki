# quick-start

```bash
# 生成项目脚本的命令
snap pipe build -pipe_path /home/liumingyue/pipeline/lncRNA/PIPE_lncRNA -param ./parameter.conf -overwrite

# 执行项目前，要先上传数据和脚本
snap mapping list -p 198 -is_not_write -is_not_immediate ### 查看有哪些需要上传的文件
snap mapping sync -p 198 -is_not_write -is_not_immediate ### 上传文件, 包括脚本, oss上存在即不会重新上传
snap mapping sync -p 198 -is_not_write -is_not_immediate -overwite ## 强制重新上传
snap mapping sync -p 198 -name sh -overwrite ## 脚本有更改, 强制重新上传脚本
snap mapping sync -p 198 -source parameter.conf -fuzzy -overwrite ## 模糊匹配parameter.conf全名, 有更改强制重新上传


#sh uploadData2OSS.sh
#sh uploadScript2OSS.sh

# 查看依赖关系是否正确
snap task cyto -pro 198 -mode module ## 查看模块之前的依赖关系
snap task cyto -pro 198 -mode app -module NovelTr_Cuffcompare ## 查看NovelTr_Cuffcompare模块APP的依赖关系

# 修改集群, 如果有需要的话
snap bcs update -p 198 -cluster cls-vlmtl84fu5l58vte25q00h
snap task update -project 198 -instance ecs.sn1.large # 修改集群相应的实例

# 将项目添加至计划任务即可执行项目
snap bcs cron -p 198 -add
snap bcs stat -h

# 不加任何参数，显示所有项目的进度
snap bcs stat

# 查看指定项目的进度
snap bcs stat -p 198

# 查看任务状态
snap task list -p 198 # 查看所有任务状态
snap task list -p 198 -module Filter_rRNA #查看Filter_rRNA模块全部任务的状态
snap task list -p 198 -status failed #查看失败的任务

# 找错Debug
snap task debug -p 198 -id 2 #查看任务2的报错日志
snap mapping list -p 198 -t 2 # 查看任务2的mapping, 也属于找错的一种
snap mapping update -p 198 -id 10 -name APP_PATH1 # 将mapping id 为10的name 更新为APP_PATH1, 其他保持不变
snap mapping add -p 198 -name a -source b -destination c -is_write/-is_not_write -is_immediate/-is_not_immediate -is_required/-is_not_required -destination d #添加新的mapping
snap task update -p 198 -id 2 -state failed #更新任务状态为failed
snap task kill -p 198 -id 2 #如果发现任务2有错但是状态已经为running或者waiting, 可以先将任务kill, 在将其任务状态更改为failed
snap task retry -p 198 -id 2 #重投任务2, 前提是任务2状态为failed

# size参数统计项目存储大小，当文件数量多时速度会较慢
snap bcs stat -size

# cost参数统计项目成本，需要先导入详单
snap bcs stat -p 198 -cost

# 将存储成本一起统计
snap bcs stat -p 198 -size -cost

# 删除计划任务
snap bcs cron -p 198 -delete
```
