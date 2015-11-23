Welcome to the centos7-arm64-docker wiki!

在官方的docker image中没有centos的image，所以我想自己做一个
参考资料：
https://wiki.centos.org/zh/Cloud/Docker
#### 0. 文件夹介绍

```
  ---
   |- docker-file //生成的centos7-arm64.img.tar.bz2文件可以使用docker import直接导成image
   |- rpm-repo    //制作centos7-arm64需要的额外rpm包，系统自带的rpm repo里没有的
   |- srpm        //上述rpm的源码
   |- ami-creator //创建工具
   |- sig-cloud-instance-build //创建docker image需要的ks文件
```

#### 1. 拷贝ami-creator代码库

git clone https://github.com/katzj/ami-creator
#### 2. 编译安装ami-creator
执行命令python setup.py build，发现提示以下错误
```
#python setup.py build
Traceback (most recent call last):
  File "setup.py", line 21, in <module>
    from ez_setup import use_setuptools
ImportError: No module named ez_setup
```
解决方法：
```
wget https://bootstrap.pypa.io/ez_setup.py
python ez_setup.py
cp ez_setup.py /usr/lib/python2.7/site-packages/
cd ami-creator/
python setup.py build
python setup.py install
```
此时运行ami-creator --help还是出现异常，提示

```
ImportError: No module named imgcreate
```
应该是缺少imgcreate文件？？
```
yum install -y python-imgcreate
```
但是目前python-imgcreate不支持aarch64架构，所以需要添加patch，修改/usr/lib/python2.7/site-packages/imgcreate/live.py内容如下
```
elif arch.startswith('arm'):
1037     LiveImageCreator = LiveImageCreatorBase
1038 elif arch.startswith('aarch64'):
1039     LiveImageCreator = LiveImageCreatorBase
1040
1041 else:
1042     raise CreatorError("Architecture not supported!")
```
此时ami-creator已经可以使用了，如下图所示：

下一步，根据ks文件来制作docker文件和镜像
#### 3. 克隆代码库sig-cloud-instance-build

git clone https://github.com/CentOS/sig-cloud-instance-build，克隆制作docker image的ks文件，这个ks文件相比正常的ks文件，精简了体积，只保持系统到70M左右，果然很牛B

```
ami-creater -c centos7-arm64.ks//如果顺利会生成centos7-arm64-xxxx.img
img2tar.sh centos7-arm64-xxxx.img//会在/tmp目录下生成一个tar.bz2的文件
docker import /tmp/centos7-arm64-xxxx.img.tar.bz2 jefby/centos-arm64
```

继续docker push jefby/centos-arm64

