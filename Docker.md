# Docker
https://ithelp.ithome.com.tw/users/20129007/ironman/4153


## Volume 在哪兒?
https://stackoverflow.com/questions/43181654/locating-data-volumes-in-docker-desktop-windows

Windows版本Docker Desktop的Volume位在
```shell
\\wsl.localhost\docker-desktop-data\data\docker\volumes
```

[![Linux icon shown as the last scrollable item in the folders pane within File Explorer](./pic/Docker/kPwZ2.png)](https://i.stack.imgur.com/kPwZ2.png)

[![\wsl.localhost\docker-desktop-data\data\docker\volumes within File Explorer](./pic/Docker/CCkb9.png)](https://i.stack.imgur.com/CCkb9.png)



## Portainer

有個畫面可以管理images, container真方便



### 安裝

安裝Docker的GUI：portainer

Linux

```shell
docker run -d \
  -p 8000:8000 \
  -p 9000:9000 \
  --name=portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer
```

Windows

```shell
docker run -d `
  -p 8000:8000 `
  -p 9000:9000 `
  --name=portainer `
  --restart=always `
  -v /var/run/docker.sock:/var/run/docker.sock `
  -v portainer_data:/data `
  portainer/portainer
```

```
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data  portainer/portainer
```


## 映像檔打包

https://philipzheng.gitbook.io/docker_practice/image/save_load

### 儲存映像檔

如果要建立映像檔到本地檔案，可以使用 `docker save` 命令。

```shell
$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
ubuntu              14.04               c4ff7513909d        5 weeks ago         225.4 MB
...
$ sudo docker save -o ubuntu_14.04.tar ubuntu:14.04
```

### 載入映像檔

可以使用 `docker load` 從建立的本地檔案中再匯入到本地映像檔庫，例如

```shell
$ sudo docker load --input ubuntu_14.04.tar
```

或

```she
$ sudo docker load < ubuntu_14.04.tar
```





## 連接到運行的docker

啟動一個 Container 並且執行 ping google.com

```shell
# docker run centos ping google.com 
# docker run -d centos ping google.com ## -d 背景執行
docker run -d --name=ping-google centos ping google.com ## -d 背景執行
```

![image-20240111172824367](./pic/Docker/image-20240111172824367.png)


```shell
docker logs -f ping-google #只監控
docker attach ping-google #可互動
```



## 刪除所有的容器

沒有在使用的

```shell
docker container prune
```

![image-20240111170259479](./pic/Docker/image-20240111170259479.png)


## 每次使用docker都要打sudo
https://linnote.com/docker-without-sudo/
https://kiiuo.com/archives/3240/linux-ubuntu-docker-%E8%AE%93%E4%BD%BF%E7%94%A8%E8%80%85%E4%B8%8D%E7%94%A8%E6%AF%8F%E6%AC%A1%E4%B8%8B-sudo-docker-%E7%9A%84%E6%96%B9%E6%B3%95/
https://blog.csdn.net/boling_cavalry/article/details/106590784

把你的使用者名稱加入docker的群組中
```bash
sudo usermod -aG docker $USER
```
之後要重開機