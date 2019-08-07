## 如何编译Linkis：
   
   从git获取项目代码后，使用maven打包项目安装包。   

   （1） **如果您是本地第一次使用，必须在最外层工程pom.xml所在目录先执行以下命令**：
   
         mvn -N  install
         
   （2） 在最外层工程pom.xml所在目录执行以下命令
      
         mvn clean install
         
   （3） 获取安装包，在工程的assembly->target目录下：
   
         wedatasphere-linkis-0.6.0-dist.tar.gz