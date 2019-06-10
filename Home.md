## 安装ss
1. apt-get install shadowsocks
2. apt install python-pip
3. pip install shadowsocks

***

## 修改ss配置
1. cd /etc/shadowsocks/
2. vi config.json
3. 配置如下
`{
    "server":"0.0.0.0",
    "server_port":8388,
    "local_address": "127.0.0.1",
    "local_port":1080,
    "password":"~123456!",
    "timeout":600,
    "method":"aes-256-cfb",
    "fast_open": false,
    "workers": 1,
    "prefer_ipv6": false
}`

***

## 启动ssserver
1. ssserver -c /etc/shadowsocks/config.json -d start

