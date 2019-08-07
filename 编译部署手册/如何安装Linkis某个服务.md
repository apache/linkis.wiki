> Linkis 单个服务的安装

## 1. 获取服务安装包
&nbsp;&nbsp;&nbsp;&nbsp;通过在我们的release的安装包里面拿到对应模块的安装包：
````bash
tar -xvzf wedatasphere-linkis-0.6.0-dist.tar.gz
cd wedatasphere-linkis-0.6.0-dist
cp ${workDir}/share/$PACKAGE_DIR/$SERVERNAME.zip  $SERVER_HOME  
#拷贝安装包到对应的安装目录比如：publicservice  需要 

````
