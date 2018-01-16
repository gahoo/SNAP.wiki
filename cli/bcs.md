# Bcs
## config
在阿里上调度任务之前，需要先配置相关参数。包括：
- 授权：`accesskey_id`，`accesskey_secret`，阿里云身份认证使用，需要保管好
- 存储：`bucket`，数据存放的Bucket
- 区域：`region`，阿里云调度区域，需要与Bucket在同一个区域内
- Docker镜像路径：`registry_path`，默认值为docker-images，一般情况无需修改
- 默认虚拟机镜像：`image`，默认值为img-ubuntu，通常无需修改

[![asciicast](https://asciinema.org/a/6eRxJBJJbNXN2A712XIt2pVMZ.png)](https://asciinema.org/a/6eRxJBJJbNXN2A712XIt2pVMZ)

```bash
# 必须配置的参数
snap bcs config -accesskey_id xxxxxxxxxxxxxxxx -accesskey_secret xxxxxxxxxxxxxxx -bucket igenecode-bcs -region cn-hangzhou
#snap bcs config -accesskey_id xxxxxxxxxxxxxxxx -accesskey_secret xxxxxxxxxxxxxxx -bucket igenecode-bcs -region cn-hangzhou -registry_path docker-images -image img-ubuntu
```
