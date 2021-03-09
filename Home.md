## 设计思想：
页面设计：文本域，编辑的文本框，滚动条，发送按钮

![](https://github.com/L-L123/image/blob/main/1614594911(1).png)

文本域（显示）：JTextArea 文本框（编辑）：JTextField，滚动条JScrollPane，发送按钮：JButton

* 客户端向服务器发送请求可分为以下步骤： 
1. 创建一个Socket实例 （创建套接字并将其连接指定主机上的指定端口）
1. 利用I/O流与服务器进行通信 （读取数据/发送数据）
1. 关闭socket 
* 服务器接收客户端请求步骤： 
1. 创建一个ServerSocket实例，监听客户端发来的请求。（可以指定连接请求的队列长度） 
1. 与客户端获取连接后，创建一个Socket实例（从请求队列中取出一个连接），利用I/O流与客户端进行通信，完毕后关闭Socket。
## socket通信原理如下
![](https://github.com/L-L123/image/blob/main/UF_0HV~LFXYM%5D8%5B2FYXU%7B%5D1.png)

1、 客户端Socket：首先调用Socket类的构造函数，以服务器的指定的IP地址或指定的主机名和指定的端口号为参数，创建一个Socket流，在创建Socket流的过程中包含了向服务器请求建立通讯连接的过程实现。

　　//创建Socket 客户端对象
　　Socket s = new Socket("127.0.0.1",6666);

2、服务器端Socket：服务器端套接字并不定位具体的客户端套接字，而是处于等待连接的状态，实时监控网络状态，等待客户端的连接请求。

　　//创建ServerSocket 服务器端对象。。
　　ServerSocket ss = new ServerSocket(6666);

3、监听服务器连接：

　　s = ss.accept();

4、 建立了客户端和服务器端通讯Socket后。就可以使用Socket的方法getInputStream()和getOutputStream()来创建输入/输出流。这样，使用Socket类后，网络输入输出也转化为使用流对象的过程。

5、 待通讯任务完毕后，我们用流对象的close()方法来关闭用于网络通讯的输入输出流,在用Socket对象的close()方法来关闭Socket。