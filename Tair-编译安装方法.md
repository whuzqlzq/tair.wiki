**测试环境：CentOS 6 / 7**

```
# clone 代码到本地
git clone https://github.com/alibaba/tair.git

# 安装必要依赖
sudo yum install -y openssl-devel libcurl-devel

# 编译依赖
./bootstrap.sh

# 检测和生成 Makefile (默认安装位置是 ~/tair_bin, 修改使用 --prefix=目标目录)
./configure

# 编译和安装到目标目录
make -j && make install
```

### 补充(编译之前执行）
1. yum install gcc
2. yum list gcc-c++      yum install gcc-c++.x86_64
3. yum install libtool.x86_64