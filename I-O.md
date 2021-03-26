## Linux操作系统中基础的概念
 - **用户空间 / 内核空间**  
现在操作系统都是采用虚拟存储器，那么对32位操作系统而言，它的寻址空间（虚拟存储空间）为4G（2的32次方）。
操作系统的核心是内核，独立于普通的应用程序，可以访问受保护的内存空间，也有访问底层硬件设备的所有权限。为了保证用户进程不能直接操作内核（kernel），保证内核的安全，操作系统将虚拟空间划分为两部分，一部分为内核空间，一部分为用户空间  
- **进程切换**  
为了控制进程的执行，内核必须有能力挂起正在CPU上运行的进程，并恢复以前挂起的某个进程的执行。这种行为被称为进程切换  
- 进程阻塞  
正在执行的进程，由于期待的某些事件未发生，如请求系统资源失败、等待某种操作的完成、新数据尚未到达或无新工作做等，则由系统自动执行阻塞原语(Block)，使自己由运行状态变为阻塞状态。可见，进程的阻塞是进程自身的一种主动行为，也因此只有处于运行态的进程（获得了CPU资源），才可能将其转为阻塞状态。当进程进入阻塞状态，是不占用CPU资源的。  
- **文件描述符**  
文件描述符（File descriptor）是计算机科学中的一个术语，是一个用于表述指向文件的引用的抽象化概念。文件描述符在形式上是一个非负整数。实际上，它是一个索引值，指向内核为每一个进程所维护的该进程打开文件的记录表。当程序打开一个现有文件或者创建一个新文件时，内核向进程返回一个文件描述符。在程序设计中，一些涉及底层的程序编写往往会围绕着文件描述符展开。但是文件描述符这一概念往往只适用于UNIX、Linux这样的操作系统  
- **缓存I/O**  
缓存I/O又称为标准I/O，大多数文件系统的默认I/O操作都是缓存I/O。在Linux的缓存I/O机制中，操作系统会将I/O的数据缓存在文件系统的页缓存中，即数据会先被拷贝到操作系统内核的缓冲区中，然后才会从操作系统内核的缓冲区拷贝到应用程序的地址空间。  
## select\poll\epoll
### select
#### select 函数
`int select(int maxfdp1,fd_set *readset,fd_set *writeset,fd_set *exceptset,const struct timeval *timeout)`  
#### 参数说明
1. **maxfdp1**：指定待测试的文件描述字个数，它的值是待测试的最大描述字加1  
 **fd_set**：存放的是文件描述符(file descriptor)，即文件句柄的集合  
2. **readset**：内核测试读文件描述符集合  
3. **writeset**：内核测试写文件描述符集合  
4. **exceptset**：内核测试异常文件描述符集合  
5. **const struct timeval timeout** ：告知内核等待所指定文件描述符集合中的任何一个就绪可花多少时间。其timeval结构用于指定这段时间的秒数和微秒数。  
**返回值**：若有就绪描述符返回其数目，若超时则为0，若出错则为-1  
#### select运行机制  
select()的机制中提供一种fd_set的数据结构，实际上是一个long类型的数组，每一个数组元素都能与一打开的文件句柄（不管是Socket句柄,还是其他文件或命名管道或设备句柄）建立联系，当调用select()时，由内核根据IO状态修改fd_set的内容，由此来通知执行了select()的进程哪一Socket或文件可读。从流程上来看，使用select函数进行IO请求和同步阻塞模型没有太大的区别，甚至还多了添加监视socket，以及调用select函数的额外操作，效率更差。
#### 优势  
用户可以在一个线程内同时处理多个socket的IO请求，减少了系统调用的次数  
#### 劣势  
* 每次调用select，都需要把fd_set集合从用户态拷贝到内核态，如果fd_set集合很大时，那这个开销也很大
* 同时每次调用select都需要在内核遍历传递进来的所有fd_set，如果fd_set集合很大时，那这个开销也很大
* 为了减少数据拷贝带来的性能损坏，内核对被监控的fd_set集合大小做了限制，并且这个是通过宏控制的，大小不可改变(限制为1024)
### poll
poll的机制与select类似，与select在本质上没有多大差别，管理多个描述符也是进行轮询，根据描述符的状态进行处理，但是poll没有最大文件描述符数量的限制
#### 函数原型
``` 
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
typedef struct pollfd {
        int fd;                         // 需要被检测或选择的文件描述符
        short events;                   // 对文件描述符fd上感兴趣的事件
        short revents;                  // 文件描述符fd上当前实际发生的事件
} pollfd_t;
```  
poll改变了文件描述符集合的描述方式，使用了pollfd结构而不是select的fd_set结构，使得poll支持的文件描述符集合限制远大于select的1024  
#### 参数说明
1. **struct pollfd *fds**： fds是一个struct pollfd类型的数组，用于存放需要检测其状态的socket描述符，并且调用poll函数之后fds数组不会被清空；  
**pollfd结构体**：表示一个被监视的文件描述符，通过传递fds指示 poll() 监视多个文件描述符。其中，结构体的events域是监视该文件描述符的事件掩码，由用户来设置这个域，结构体的revents域是文件描述符的操作结果事件掩码，内核在调用返回时设置这个域
2. **nfds_t nfds**：记录数组fds中描述符的总数量  
**返回值**：int 函数返回fds集合中就绪的读、写，或出错的描述符数量，返回0表示超时，返回-1表示出错；  
### epoll
epoll在Linux2.6内核正式提出，是基于事件驱动的I/O方式，相对于select来说，epoll没有描述符个数限制，使用一个文件描述符管理多个描述符，将用户关心的文件描述符的事件存放到内核的一个事件表中，这样在用户空间和内核空间的copy只需一次  
#### 函数
```
int epoll_create(int size);
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
int epoll_wait(int epfd, struct epoll_event * events, int maxevents, int timeout);
```
##### epoll_create：函数创建一个epoll句柄，参数size表明内核要监听的描述符数量。调用成功时返回一个epoll句柄描述符，失败时返回-1  
##### epoll_ctl： 函数注册要监听的事件类型  
**参数解释**：  
- **epfd** ：表示epoll句柄  
- **op**： 表示fd操作类型，有如下3种：  
&nbsp;&nbsp; EPOLL_CTL_ADD 注册新的fd到epfd中  
&nbsp;&nbsp; EPOLL_CTL_MOD 修改已注册的fd的监听事件  
&nbsp;&nbsp; EPOLL_CTL_DEL 从epfd中删除一个fd  
- **fd**：是要监听的描述符  
- **event**：表示要监听的事件  
epoll_event 结构体定义如下：  
```
struct epoll_event {
    __uint32_t events;  /* Epoll events */
    epoll_data_t data;  /* User data variable */
};
typedef union epoll_data {
    void *ptr;
    int fd;
    __uint32_t u32;
    __uint64_t u64;
} epoll_data_t;
```
##### **epoll_wait**：函数等待事件的就绪，成功时返回就绪的事件数目，调用失败时返回 -1，等待超时返回 0。
&nbsp; 1. **epfd**：是epoll句柄  
&nbsp; 2. **events**：表示从内核得到的就绪事件集合  
&nbsp; 3. **maxevents**：告诉内核events的大小  
&nbsp; 4. **timeout**：表示等待的超时事件  

&nbsp; &nbsp; epoll是Linux内核为处理大批量文件描述符而作了改进的poll，是Linux下多路复用IO接口select/poll的增强版本，它能显著提高程序在大量并发连接中只有少量活跃的情况下的系统CPU利用率。原因就是获取事件的时候，它无须遍历整个被侦听的描述符集，只要遍历那些被内核IO事件异步唤醒而加入Ready队列的描述符集合就行了。  
&nbsp; &nbsp; epoll除了提供select/poll那种IO事件的水平触发（Level Triggered）外，还提供了边缘触发（Edge Triggered），这就使得用户空间程序有可能缓存IO状态，减少epoll_wait/epoll_pwait的调用，提高应用程序效率。  
- 水平触发（LT）：默认工作模式，即当epoll_wait检测到某描述符事件就绪并通知应用程序时，应用程序可以不立即处理该事件；下次调用epoll_wait时，会再次通知此事件
- 边缘触发（ET）：当epoll_wait检测到某描述符事件就绪并通知应用程序时，应用程序必须立即处理该事件。如果不处理，下次调用epoll_wait时，不会再次通知此事件。（直到你做了某些操作导致该描述符变成未就绪状态了，也就是说边缘触发只在状态由未就绪变为就绪时只通知一次）。  
&nbsp; &nbsp; LT和ET原本应该是用于脉冲信号的，可能用它来解释更加形象。Level和Edge指的就是触发点，Level为只要处于水平，那么就一直触发，而Edge则为上升沿和下降沿的时候触发。比如：0->1 就是Edge，1->1 就是Level。  
ET模式很大程度上减少了epoll事件的触发次数，因此效率比LT模式下高  
**总结：**

|  | select | poll | epoll |
| :----: | :----: | :----: | :----: |
| 操作方式 | 遍历 | 遍历 | 回调 |
| 底层实现 | 数组 | 链表 | 红黑树 |
| IO效率 | 每次调用都进行线性遍历，时间复杂度为O(n) | 每次调用都进行线性遍历，时间复杂度为O(n) | 事件通知方式，每当fd就绪，系统注册的回调函数就会被调用，将就绪fd放到readyList里面，时间复杂度O(1) |
| 最大连接数 | 1024（x86）或2048（x64） | 无上限 | 无上限 |
| fd拷贝 | 每次调用select，都需要把fd集合从用户态拷贝到内核态 | 每次调用poll，都需要把fd集合从用户态拷贝到内核态 | 调用epoll_ctl时拷贝进内核并保存，之后每次epoll_wait不拷贝 |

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
