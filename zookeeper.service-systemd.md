# 配置zookeeper.service

`vi /etc/systemd/system/zookeeper.service`

`systemctl daemon-reload`

`systemctl start zookeeper.service`

## zookeeper.service配置如下
```vi /etc/systemd/system/zookeeper.service
[Unit]
Description=Apache Zookeeper server 
Documentation=http://zookeeper.apache.org
Requires=network.target remote-fs.target
After=network.target remote-fs.target

[Service]
Type=forking
User=zookeeper
Group=zookeeper
#####重要的是这里，自定义log目录，以及zookeeper目录。#####
Environment=/opt/zookeeper/
Environment=ZOO_LOG_DIR=/var/log/zookeeper/
ExecStart=/opt/zookeeper-3.4.12/bin/zkServer.sh start /opt/zookeeper-3.4.12/conf/zoo.cfg
ExecStop=/opt/zookeeper-3.4.12/bin/zkServer.sh stop
ExecReload=/opt/zookeeper-3.4.12/bin/zkServer.sh restart
Restart=always

[Install]
WantedBy=multi-user.target
```