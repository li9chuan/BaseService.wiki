## 1.xampp   

### xampp集成了mysql && apache，下载并安装。
https://www.apachefriends.org/download.html


## 2.web服务器

### web服务器用于:


```
1.登录验证。

2.分配前端服务器(FES)给客户端。

3.与其它第三方接口对接，可与游戏服通信。
```

### 部署：
```
1. 拷贝 BaseService\tools\server\www  目录 到 xampp\htdos 下

2. 修改 xampp\htdocs\www\login\config.php 

3. 启动 mysql && apache
```


## 3.游戏服务器组

### 启动游戏服务器：
```
\BaseService\code\EVA\server\_shard_start.bat
```

