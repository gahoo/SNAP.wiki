# Pipe
## build
依据配置文件`parameters.conf`，生成项目脚本与数据库。
- pipe_path：流程本地路径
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
# -pipe_path和-param是必须的两个参数，分别设置流程路径和配置文件路径
# 生成项目脚本的命令
snap pipe build -pipe_path /home/lijiaping/BCS/ -param /home/lijiaping/BCS/parameter.conf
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
