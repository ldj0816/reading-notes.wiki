BIO:  
优点：可以接收很多链接  
缺点：线程过度浪费，CPU 调度消耗   
根源：BLOCKING 阻塞： accept recv  
解决方案： NONBLOCKING 非阻塞  
NIO:  
java： new IO  
操作系统：non blocking  
优势：规避多线程的C10K
弊端：假设10000个连接，只有一个发来数据，每循环一次，必须向内核发送10000次recv系统调用，那么有9999次是无意义的，消耗时间和系统资源（用户空间向内核的循环遍历，复杂度在系统调用上）  
多路复用器：  
select(fds) 1024的限制    
poll(fds)  
acceept(fd)   
recv(fd)  
select\poll\多路复用  
优势:通过一次调用将fds(文件描述符) 传递给内核，内核进行遍历，这种遍历减少了系统调用的次数  
弊端：  
1、重复传递fd, 解决方案：内核开辟空间保留fd  
2、每次select、poll，都要重新遍历全量的fd(计组深度知识，中断，callback、增强)  
epoll:  
