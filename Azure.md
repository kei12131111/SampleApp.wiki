# Azure

## VM構築

* JDK
  * https://docs.microsoft.com/ja-jp/java/openjdk/download

```
sudo rpm -Uvh https://packages.microsoft.com/config/centos/7/packages-microsoft-prod.rpm
sudo yum install msopenjdk-11
```

* Tomcat
  * https://qiita.com/taumax/items/11a3e67c265b6ba71838

```
useradd -s /sbin/nologin tomcat
curl -O http://ftp.riken.jp/net/apache/tomcat/tomcat-9/v9.0.55/bin/apache-tomcat-9.0.55.tar.gz
```


