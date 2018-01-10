# App
## build
直接将App渲染成脚本，主要用于测试App是否编写正确。
[![asciicast](https://asciinema.org/a/pxDkCMSgDEpx2wYuj2APVEN55.png)](https://asciinema.org/a/pxDkCMSgDEpx2wYuj2APVEN55)
```bash
# -name App路径，`.`为当前路径
snap app build -name .
# 也可以直接设置config文件的路径
snap app build -config config.yaml
# 加上-param参数，测试App的参数和输入
snap app build -name . -param ../../parameter.conf
# 加上-depend参数，测试App在Module中的表现
snap app build -name . -param ../../parameter.conf -depend ../dependencies.yaml
# 加上-out参数，输出测试脚本至指定文件，支持jinja模板
snap app build -name . -param ../../parameter.conf -depend ../dependencies.yaml -out wc_{{parameters.sample_name}}.sh
```
