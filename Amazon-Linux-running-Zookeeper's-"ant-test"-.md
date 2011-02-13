bc.. $ sudo yum -y install java-1.6.0-openjdk emacs git ant krb5-server ant-junit automake autoconf gcc.x86_64 gcc-c++.x86_64 libtool.x86_64 

_note from some of the above packages that we're using the 64-bit Amazon Linux architecture._

bc.. $ git clone git://github.com/ekoontz/zookeeper.git
$ cd zookeeper
$ git checkout sasl
$ ant clean test



