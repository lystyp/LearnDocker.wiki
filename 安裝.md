Welcome to the LearnDocker wiki!
1.
Docker有兩種版本可以安裝，
如果是windows 10 的教育版或企業版，有支援Hyper V，
則可以直接裝 Docker Desktop for Windows
https://docs.docker.com/docker-for-windows/

2.如果是mac或是windows10以下不支援Hyper V，
則可以裝
Docker Toolbox on Windows
https://docs.docker.com/toolbox/toolbox_install_windows/
記得檢查一下自己的作業系統織布支援虛擬機
Run a tool like the Microsoft® Hardware-Assisted Virtualization Detection Tool or Speccy, and follow the on-screen instructions. 

兩種差別在，Hyper V是windows內建的虛擬環境，
如果是用2.Docker Toolbox on Windows，
他的做法是用Oracle VM VirtualBox來建個類似虛擬機的環境跑docker，Hyper V來的厲害



參考:
http://www.docker.org.cn/book/docker/what-is-docker-16.html