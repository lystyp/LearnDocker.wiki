介紹
https://zhuanlan.zhihu.com/p/35102874

反正就是可以在非linux的作業系統上建一個linux虛擬機，然後就可以在這個虛擬機裡面跑docker惹

--
docker-machine ls
可以秀出所有的虛擬機
--
docker-machine env 虛擬機NAME
可以讓當下的cmd在指定的虛擬機底下跑
或是
 docker-machine ssh default
直接進虛擬機
--
