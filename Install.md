以CentOS6.6系统为例，以下为安装命令：

**1、安装git（>=1.8）：**

wget -O /etc/yum.repos.d/PUIAS_6_computational.repo https://gitlab.com/gitlab-org/gitlab-recipes/raw/master/install/centos/PUIAS_6_computational.repo

wget -O /etc/pki/rpm-gpg/RPM-GPG-KEY-puias http://springdale.math.ias.edu/data/puias/6/x86_64/os/RPM-GPG-KEY-puias && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-puias

rpm -qa gpg*

yum repolist

yum --enablerepo=PUIAS_6_computational install git

若你的yum源本身就能安装git1.8那就直接yum install git就好了

当然你也可以直接下载zip代码包解压到相应目录安装

**2、安装glibc（>=2.3）：**

yum install glibc

rpm -qa glibc

**3、安装libevent（>=1.4）：**

yum install libevent-devel

rpm -qa libevent

**4、安装logadmin：**

cd /usr/local

git clone https://github.com/gqy2468/logadmin.git

cd logadmin

./configure

make

**5、启动及配置logadmin：**

cd /usr/local/logadmin

主服务启动：./logadmin -l10.9.215.120 -p8706 -d

从服务启动：./logadmin -l10.9.215.89 -p8706 -s -d

访问地址：http://10.9.215.120:8706/

日志目录配置：vim conf/logadmin.conf

停止服务命令：pgrep logadmin | xargs kill -s 9 

查看命令帮助：./logadmin -h

**6、卸载logadmin：**

cd /usr/local/logadmin

make clean

cd /usr/local

rm logadmin/ -rf

