-----------
container ping不出去 :
不只在contaoner裡面ping不出去，
用Docker Quickstart Terminal也ping不出去，
推測:
雖然我是用windows的作業系統，
因為Docker Quickstart Terminal可以下linux指令，所以這時下ping應該是在docker-machine建出來的虛擬機跑的，
所以總結問題出在docker-machine建出來的虛擬機有問題，看起來是公司內網的問題，改用手機網路就正常了
----------
local的port還是連不到container!!
原因還是跟docker-machine有關==
因為我是建虛擬機，container是連到虛擬機的127.0.0.1，
一台電腦可以用docker-machine建很多虛擬機，每一台的虛擬機的127.0.0.1都會用不同的IP讓電腦可以連，
怎麼查那個IP?
https://forums.docker.com/t/cant-connect-to-container-on-localhost-with-port-mapping/52716/13
If you’re using (Docker Toolbox), then any port you publish with (docker run -p) will be published on the Toolbox VM’s private IP address. Command (docker-machine ip) will tell you the correct IP address to use. It is frequently 192.168.99.100. Then you can browse to (192.168.99.100:8080) instead of (localhost:8080).

------------------
docker file 裡面的EXPOSE 8888沒有作用
因為
https://yeasy.gitbooks.io/docker_practice/image/dockerfile/expose.html
EXPOSE 仅仅是声明容器打算使用什么端口而已，并不会自动在宿主进行端口映射。
所以還是需要用-p 8888:8888