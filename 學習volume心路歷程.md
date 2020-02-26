1.
volume是在docker主機底下分配一個空間給各個container共用存取資料，
---
docker volume ls
可以列出主機底下所有的volume
---
docker volume inspect VOLUME_NAME
可以列出volume的詳細資訊，包括路徑，
但這個路徑是指主機內的路徑(linux)，
我用windows所以是用docker machine建的虛擬機，
要找實際上windows的路徑在哪，就先找虛擬機的路徑在哪吧~
---
docker-machine env
可看虛擬機的詳細配置
https://www.itread01.com/content/1546572317.html
docker machine 詳細指令
---
docker-machine ssh           Log into or run a command on a machine with SSH. 使用SSH登入或執行機器上的命令
用這個指令就可以進docker 主機下指令了
---
用docker run -v 來簡單建volume
https://ithelp.ithome.com.tw/articles/10192397

用DockerFile來建Volume
並用
docker run --volumes-from
多個container 共享volume
https://ithelp.ithome.com.tw/articles/10192703

-------------------------------------------------------------

如果是用hyper-v跑怎麼辦?
hyper-v是用docker desktop來跑docker虛擬機，而不是用docker machine，
所以去右下角小圖示那邊打開docker desktop的dashboard，他的setting的resources有一個選項是可以分享電腦上的某個硬碟給docker用，
然後我run container的時候指定volume的實體路徑就可以直接用windows底下的路徑
像是
docker run -it -v G:\Gitlab:/test ubuntu /bin/bash