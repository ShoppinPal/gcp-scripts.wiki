## Install
```
    1  sudo apt-get update
    2  sudo apt-get install python-software-properties
    3  sudo add-apt-repository ppa:webupd8team/java
    4  sudo apt-get update
    5  sudo apt-get install oracle-java7-installer
    6  java -version
    7  wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.1.2.deb
    9  vim /etc/elasticsearch/elasticsearch.yml
   10  sudo service elasticsearch restart
   11  curl -X GET 'http://localhost:9200'
       {
         "status" : 200,
         "name" : "Myron MacLain",
         "version" : {
           "number" : "1.1.2",
           "build_hash" : "e511f7b28b77c4d99175905fac65bffbf4c80cf7",
           "build_timestamp" : "2014-05-22T12:27:39Z",
           "build_snapshot" : false,
           "lucene_version" : "4.7"
         },
         "tagline" : "You Know, for Search"
       }
   12  find / -name elasticsearch
       /var/log/elasticsearch
       /var/lib/elasticsearch
       /usr/share/lintian/overrides/elasticsearch
       /usr/share/elasticsearch
       /usr/share/elasticsearch/data/elasticsearch
       /usr/share/elasticsearch/bin/elasticsearch
       /usr/share/doc/elasticsearch
       /etc/init.d/elasticsearch
       /etc/default/elasticsearch
       /etc/elasticsearch
       /tmp/elasticsearch
```