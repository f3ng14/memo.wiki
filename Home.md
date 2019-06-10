安装ss
apt-get install shadowsocks
apt install python-pip
pip install shadowsocks

修改ss配置
cd /etc/shadowsocks/
vi config.json

{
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
}

ssserver -c /etc/shadowsocks/config.json -d start

