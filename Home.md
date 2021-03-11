## 设计思想：
### 页面设计：
   ### 客户端窗口：
窗口头名，文本域，编辑的文本框，滚动条，发送按钮
  
![](https://github.com/L-L123/image/blob/main/1614594911(1).png)

1. 文本域（显示）：JTextArea -->不能直接在文本框中编辑，只能显示内容
1. 文本框（编辑）：JTextField-->编辑要发送的内容，**如果输入的为空，则提示不能为空**
1. 滚动条JScrollPane-->文本域的内容较多时，可以上下调动
1. 发送按钮：JButton-->点击按钮时发送文本框的内容**（实现监听）**
###   服务器窗口：文本域，按钮
![](https://github.com/L-L123/image/blob/main/JO%6004Y2DA8GRQJHBIMPFW2X.png)

文本域：显示连接上的客户端的信息
按钮：开始按钮（点击按钮时，接受客户端连接并且时刻监听接受消息）停止按钮（不在接收消息）

### 通信过程：
1. 点击服务器的开始按钮后，开始启动服务器，等待来自客户端的连接请求，当客户端连上之后开始传输数据到服务器上，实现有多个客户端的连接时用到多线程

![](https://github.com/L-L123/image/blob/main/send.png)

具体实现：在启动服务器的方法中（由一个客户端发送消息到多个客户端发送消息，**多线程问题**）
*     1、创建一个serversocket对象，声明端口号  
*     2、调用accept（）方法进入等待客户端连接状态 
*     3、通过getinputstream（）方法创建输入流使服务器可以得到客户端发送的消息
客户端发送信息到服务器：
*       1、创建一个socket对象，指定IP地址和端口号
*       2、通过getOutputStream()方法创建创建输出流使客户端发送出消息到服务器
1. 接受
![](https://github.com/L-L123/image/blob/main/receive.png)
## socket通信原理如下
![](https://github.com/L-L123/image/blob/main/UF_0HV~LFXYM%5D8%5B2FYXU%7B%5D1.png)
* 客户端向服务器发送请求可分为以下步骤：

1、 客户端Socket：首先调用Socket类的构造函数，以服务器的指定的IP地址或指定的主机名和指定的端口号为参数，创建一个Socket流，在创建Socket流的过程中包含了向服务器请求建立通讯连接的过程实现。

　　//创建Socket 客户端对象
　　Socket s = new Socket("127.0.0.1",端口号);

2、服务器端Socket：服务器端套接字并不定位具体的客户端套接字，而是处于等待连接的状态，实时监控网络状态，等待客户端的连接请求。

　　//创建ServerSocket 服务器端对象。。
　　ServerSocket ss = new ServerSocket(端口号);

3、监听服务器连接：

　　s = ss.accept();

4、 建立了客户端和服务器端通讯Socket后。就可以使用Socket的方法getInputStream()和getOutputStream()来创建输入/输出流。这样，使用Socket类后，网络输入输出也转化为使用流对象的过程。

5、 待通讯任务完毕后，我们用流对象的close()方法来关闭用于网络通讯的输入输出流,在用Socket对象的close()方法来关闭Socket。