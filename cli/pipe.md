#Pipe
## build
依据配置文件`parameters.conf`，生成项目脚本。
[![asciicast](https://asciinema.org/a/fzpx1YryAHcutrIN6G4wsLvu4.png)](https://asciinema.org/a/fzpx1YryAHcutrIN6G4wsLvu4)
```bash
# 生成项目脚本用到的是pipe build
snap pipe build -h
# -pipe_path和-param是必须的两个参数，分别设置流程路径和配置文件路径
# 生成项目脚本的命令
snap pipe build -pipe_path /home/lijiaping/BCS/ -param /home/lijiaping/BCS/parameter.conf
# 执行项目前，要先上传数据和脚本
sh uploadData2OSS.sh
sh uploadScript2OSS.sh
# 将项目添加至计划任务即可执行项目
snap bcs cron -p BYHKTW00320170-test -add
# 对于在本地执行的项目而言，执行pymonitor.sh即可在本地执行任务
# sh pymonitor.sh
```
