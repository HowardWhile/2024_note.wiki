# Omniverse

## 想多加一些viewport

https://forums.developer.nvidia.com/t/no-add-viewport-button-available-in-isaac-sim/238048

## CUDA
https://developer.nvidia.com/cuda-downloads

## NVIDIA Container Toolkit
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html#configuring-docker

Docker指令不用sudo執行的方法
https://medium.com/devops-technical-notes-and-manuals/how-to-run-docker-commands-without-sudo-280adadd19814198f

## cuMotion
https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/index.html




## 方向與角度

### 設定上方軸為 Z 

https://forums.developer.nvidia.com/t/set-up-axis-to-z-not-y/276969

先確認該系統的軸方向為何，如圖朝上的是Y軸![image-20240711131550082](./pic/Omniverse/image-20240711131550082.png)

![image-20240711131430428](./pic/Omniverse/image-20240711131430428.png)

按照步驟設定成Z軸朝上

![image-20240711131918264](./pic/Omniverse/image-20240711131918264.png)

如果之後new新的環境時，方向預設值要改變為Z軸朝上，可以這樣設定

![image-20240711113129036](./pic/Omniverse/image-20240711113129036.png)

![image-20240711132250905](./pic/Omniverse/image-20240711132250905.png)





### 設定長度單位是公尺(m)

先確認該系統的單位是甚麼，如圖長度單位是公分

![image-20240711132458876](./pic/Omniverse/image-20240711132458876.png)

![image-20240711132420621](./pic/Omniverse/image-20240711132420621.png)



按照步驟設定長度單位為公尺

![image-20240711132647332](./pic/Omniverse/image-20240711132647332.png)



如果之後new新的環境時，長度預設值要改變成公尺，可以這樣設定

![image-20240711113129036](./pic/Omniverse/image-20240711113129036.png)

![image-20240711132848724](./pic/Omniverse/image-20240711132848724.png)



### 原本可以加入的Assetes怎麼看不到了

會出現這樣的錯誤訊息

[![image-20240711150401275](./pic/Omniverse/image-20240711150401275.png)](https://youtu.be/jR5Qq7TMUCM)

其實只是顯示的比例的問題 https://youtu.be/jR5Qq7TMUCM

