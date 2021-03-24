BIO:  
优点：可以接收很多链接  
缺点：线程过度浪费，CPU 调度消耗   
根源：BLOCKING 阻塞： accept recv  
解决方案： NONBLOCKING 非阻塞  
NIO:  
java： new IO  
操作系统：non blocking   