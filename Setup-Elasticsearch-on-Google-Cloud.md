## Install
```
    0  sudo su
    1  sudo apt-get update
    2  sudo apt-get install python-software-properties
    3  sudo add-apt-repository ppa:webupd8team/java
    4  sudo apt-get update
    5  sudo apt-get install tree
    6  sudo apt-get install oracle-java7-installer
    7  java -version
    8  wget https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.1.2.deb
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

## Add plugin
```
   36  cd /usr/share/elasticsearch
   37  tree -L 1
       .
       ├── bin
       ├── core-signatures.txt
       ├── data
       ├── lib
       └── plugins
   38  service elasticsearch status
        * elasticsearch is running
   39  service elasticsearch stop
        * Stopping Elasticsearch Server [ OK ]
   40  service elasticsearch status
        * elasticsearch is not running
   41  ./bin/plugin -i mobz/elasticsearch-head
       -> Installing mobz/elasticsearch-head...
       Trying https://github.com/mobz/elasticsearch-head/archive/master.zip...
       Downloading
       ...DONE
       Installed mobz/elasticsearch-head into /usr/share/elasticsearch/plugins/head
       Identified as a _site plugin, moving to _site structure ...
   42  ./bin/plugin -i elasticsearch/marvel/latest
   43  service elasticsearch start
        * Starting Elasticsearch Server [ OK ]
   44  service elasticsearch status
        * elasticsearch is running
```

## Administrative Tasks
```
   ## Elasticsearch on 64 bit Linux now uses mmapfs by default. 
   ## Make sure that you set MAX_MAP_COUNT to a sufficiently high number.
   ## The RPM and Debian packages default this value to 262144.
   11  sysctl vm.max_map_count
   12  curl http://localhost:9200/_nodes/process?pretty
       {
         "cluster_name" : "...",
         "nodes" : {
           "hHZH7A4jS2qxBiMByJBSaA" : {
             "name" : "Myron MacLain",
             "transport_address" : "inet[/xx.xxx.xx.xx:xxxx]",
             "host" : "elasticsearch-1-1.c.xxx-xxx-xxx.internal",
             "ip" : "xx.xxx.xx.xx",
             "version" : "1.1.2",
             "build" : "e511f7b",
             "http_address" : "inet[/xx.xxx.xx.xx:xxxx]",
             "process" : {
               "refresh_interval" : 1000,
               "id" : 3866,
               "max_file_descriptors" : 65535,
               "mlockall" : false
             }
           }
         }
       }
```

