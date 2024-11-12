参考 https://github.com/233boy/v2ray/wiki/V2Ray搭建详细图文教程/

# 安装v2ray

wget https://git.io/v2ray.sh && bash v2ray.sh

安装完成返回如下信息 链接 (URL)可以直接使用：
```
使用协议: VMess-TCP
-------------- VMess-TCP-59817.json -------------
协议 (protocol) 	= vmess
地址 (address) 		= 43.207.160.218
端口 (port) 		= 59817
用户ID (id) 		= 81889624-5a80-4115-ac80-264f6ef97fdd
传输协议 (network) 	= tcp
伪装类型 (type) 	= none

警告! 首次安装请查看脚本帮助文档: https://233boy.com/v2ray/v2ray-script/

------------- 链接 (URL) -------------
vmess://eyJ2IjoyLCJwcyI6IjIzM2JveS10Y3AtNDMuMjA3LjE2MC4yMTgiLCJhZGQiOiI0My4yMDcuMTYwLjIxOCIsInBvcnQiOiI1OTgxNyIsImlkIjoiODE4ODk2MjQtNWE4MC00MTE1LWFjODAtMjY0ZjZlZjk3ZmRkIiwiYWlkIjoiMCIsIm5ldCI6InRjcCIsInR5cGUiOiJub25lIiwicGF0aCI6IiJ9lkIjoiMCIsIm5ldCI6InRjcCIsInR5cGUiOiJub25lIiwicGF0aCI6IiJ9
```


# 如果要使用TLS（传输层安全性协议）
命令行输入 v2ray

![image](https://github.com/user-attachments/assets/93ad9363-3d03-4f85-b82c-f6fbc679667a)

选择1 添加配置

然后选择 5 VMess-WS-TLS  输入域名即可

配置完成会返回带有域名的链接 (URL) 导入即可
```
-------------- VMess-WS-TLS-vmess-ws-tls.l-k-e.shop.json -------------
协议 (protocol)     = vmess
地址 (address)         = vmess-ws-tls.l-k-e.shop
端口 (port)         = 443
用户ID (id)         = bd2ad5e0-9f55-43c8-9bb0-d589f72d5dfd
传输协议 (network)     = ws
伪装域名 (host)     = vmess-ws-tls.l-k-e.shop
路径 (path)         = /bd2ad5e0-9f55-43c8-9bb0-d589f72d5dfd
传输层安全 (TLS)     = tls
------------- 链接 (URL) -------------
vmess://eyJ2IjoyLCJwcyI6IjIzM2JveS13cy12bWVzcy13cy10bHMubC1rLWUuc2hvcCIsImFkZCI6InZtZXNzLXdzLXRscy5sLWstZS5zaG9wIiwicG9ydCI6IjQ0MyIsImlkIjoiYmQyYWQ1ZTAtOWY1NS00M2M4LTliYjAtZDU4OWY3MmQ1ZGZkIiwiYWlkIjoiMCIsIm5ldCI6IndzIiwiaG9zdCI6InZtZXNzLXdzLXRscy5sLWstZS5zaG9wIiwicGF0aCI6Ii9iZDJhZDVlMC05ZjU1LTQzYzgtOWJiMC1kNTg5ZjcyZDVkZmQiLCJ0bHMiOiJ0bHMifQ==
------------- END -------------
```



下载客户端windows
https://github.com/2dust/v2rayN/releases

复制上面的url 导入即可

![image](https://github.com/user-attachments/assets/3aaafca3-ac73-4609-aa40-5aea016931e5)

