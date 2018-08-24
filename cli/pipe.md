# Pipe
与流程管理相关的命令

[![asciicast](https://asciinema.org/a/bvVPov3kzxCZZv0qLSuWYkWq3.png)](https://asciinema.org/a/bvVPov3kzxCZZv0qLSuWYkWq3)

## add
从远程仓库安装新流程
- url：远程仓库链接
- name：流程名称，
- destination：安装路径，默认为用户home路径下
- overwrite：如果本地已存在是否覆盖安装

```bash
# 在线安装流程
snap pipe add -url ssh://git@gitlab.igenecode.com:10022/RNA/PIPE_RNAdenovo.git -name RNAdenovo
# 若本地已存在，覆盖安装
snap pipe add -url ssh://git@gitlab.igenecode.com:10022/RNA/PIPE_RNAdenovo.git -name RNAdenovo -overwrite
# 省略name参数则使用仓库名作为流程名
snap pipe add -url ssh://git@gitlab.igenecode.com:10022/RNA/PIPE_RNAdenovo.git
# 设置安装路径
snap pipe add -url ssh://git@gitlab.igenecode.com:10022/RNA/PIPE_RNAdenovo.git -dest /home/lijiaping/pipelines
```

## list
查看已经安装好的流程
- name：流程名，支持模糊匹配

```bash
# 列出符合条件的流程
snap pipe list
# 筛选出名字中带有RNA的流程
snap pipe list -name RNA
```

## switch
切换流程版本
- name：流程名，不支持模糊匹配
- version：需要切换的版本

```bash
# 切换至v2.1_4
snap pipe switch -name RNAdenovo -version v2.1_4
```

## upgrade
从版本仓库更新流程
- name：流程名，不支持模糊匹配
- refspec：通常不需要手动设置，详细请参考[Git文档](https://git-scm.com/book/zh/v1/Git-%E5%86%85%E9%83%A8%E5%8E%9F%E7%90%86-The-Refspec)

```bash
# 更新至最新版
snap pipe upgrade -name RNAdenovo
# 手动设置refspec
snap pipe upgrade -name RNAdenovo -refspec +refs/heads/master:refs/remotes/origin/master
```

## deploy
在使用流程之前，需要将流程部署至阿里云OSS。部署前本地会先自动切换到相应版本。
- name：流程名，不支持模糊匹配
- version：需要部署的版本

```bash
# 默认部署最新版本
snap pipe deploy -name RNAdenovo
# 部署指定版本
snap pipe switch -name RNAdenovo -version v2.1_4
```

## remove
删除本地和阿里上部署的流程
- name：流程名，不支持模糊匹配
- version：需要配合aliyun参数使用，删除在对应在阿里上部署的版本
- aliyun：是否同时删除阿里上的流程

```bash
# 默认仅删除本地的流程
snap pipe remove -name PIPE_RNAdenovo
# 同时删除阿里上v2.1_5版的流程
snap pipe remove -name PIPE_RNAdenovo -aliyun -version v2.1_5
# 同时删除阿里上所有版本版的流程
snap pipe remove -name PIPE_RNAdenovo -aliyun
```

## show
显示指定流程的说明文档
- name：流程名，不支持模糊匹配

```bash
# 展示RNAdenovo流程的文档
snap pipe show -name RNAdenovo
```

## build
依据配置文件`parameters.conf`，生成项目脚本与数据库。
- name：流程名
- pipe_path：流程本地路径，若设置参数name，此参数将会被忽略
- proj_name：项目名，建议省略，会自动从parameters.conf中获取
- param：项目配置文件parameters.conf路径
- pymonitor_path：pymonitor路径，生成本地流程时使用
- priority：本地SGE优先级设置
- queue：本地SGE队列设置
- out：项目工作目录，建议省略，自动从parameters.conf中获取
- overwrite：修改parameters.conf重新生成项目时是否覆盖snap.db
- verbose：当碰到问题时，建议打开以显示更多信息帮助debug

[![asciicast](https://asciinema.org/a/fzpx1YryAHcutrIN6G4wsLvu4.png)](https://asciinema.org/a/fzpx1YryAHcutrIN6G4wsLvu4)
```bash
# 生成项目脚本用到的是pipe build
snap pipe build -h
# -pipe_path/-name和-param是必须的两个参数，分别设置流程路径和配置文件路径
# 生成项目脚本的命令
snap pipe build -pipe_path /home/lijiaping/BCS/ -param /home/lijiaping/BCS/parameter.conf
# 用流程名生成项目脚本的命令
snap pipe build -name BCStest -param /home/lijiaping/BCS/parameter.conf
# 覆盖snap.db
snap pipe build -pipe_path /home/lijiaping/BCS/ -param /home/lijiaping/BCS/parameter.conf -overwrite
# 显示更多信息
snap pipe build -pipe_path /home/lijiaping/BCS/ -param /home/lijiaping/BCS/parameter.conf -overwrite -verbose
# 执行项目前，要先上传数据和脚本
sh uploadData2OSS.sh
sh uploadScript2OSS.sh
# 将项目添加至计划任务即可执行项目
snap bcs cron -p BYHKTW00320170-test -add
# 对于在本地执行的项目而言，执行pymonitor.sh即可在本地执行任务
# sh pymonitor.sh
```
