1. 下载Centos的镜像；
2. docker run -it -d --name tair --shm-size="1g" -p 15198:5198 -p 15191:5191 b2ab0ed558bb
说明：--shm-size 指定共享内存大小