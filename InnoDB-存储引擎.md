## 2.6 InnoDB 关键特性
- 插入缓冲（insert buffer） 
- 两次写（Double Write）
- 自适应哈希索引（Adaptive Hash Index）
- 异步IO (Async IO)
- 刷新邻接页

### 2.6.1 插入缓冲

#### 1.Insert Buffer

对于非聚集索引的插入或更新操作，不是每次都插入到索引页中，而是先判断插入的非聚集索引是否在缓冲池，若在，直接插入；若不在，则先放入到一个Insert Buffer中。然后再以一定的频率和情况下进行Insert Buffer 和辅助索引的叶子节点merge操作。因此就能将多个插入合并到一个操作中（因为在一个索引页），大大提高了非聚集索引的性能。
Insert Buffer 使用时需满足一下条件：
- 索引是辅助索引
- 索引不是唯一的

索引不是唯一的，因为在插入时数据库并不去查找索引页来判断插入记录的唯一性，如果去查找，又会有离散读取的情况发生，导致Insert Buffer 失去了意义

#### 2.Change Buffer

Change Buffer 可以看做 Insert Buffer的升级，InnoDB存储引擎可以对DML操作——INSERT、DELETE、UPDATE分别对应的缓冲是：Insert Buffer、Delete Buffer、Purge buffer。
Change Buffer 适用的对象依然是*非唯一的辅助索引* 。对update 的操作分为两个过程：
- 将记录标记为删除
- 真正将记录删除
因此 Delete Buffer 对应的是UPDATE操作的第一个过程，Purge buffer对应的是第二个过程，即将记录真正删除

#### 3.Insert Buffer 的内部实现

Insert Buffer 的数据结构是一颗B+树，且全局只有一个，负责对所有的辅助索引进行Insert Buffer。这个B+树存放在共享表空间中，默认也是ibdata1。 此树的非叶子节点存放的是查询的search key 构造如下：
|  |  |  |
| :-----| ----: | :----: |
| space  | marker | offerset |

search key 一共占9个字节 space 表示待插入记录所占表空间的id,在InnoDB 中每个表有唯一的space id,space 占4字节，marker占1字节，表示兼容老版本的Insert Buffer，Offerset 表示页所在的偏移量。  
  启用Insert Buffer后辅助索引页中的记录可能被插入到Insert Buffer 的B+树中，因此为了保证，每次merge buffer 都必须成功，需要有一个特殊的页来记录每个索引的可用空间，瓷业类型为 Insert Buffer Bitmap
#### 4.Merge Insert Buffer
Merge Insert Buffer的操作可能发生以下几种情况：
- 辅助索引被读取到缓冲池中
- Insert Buffer Bitmap 页追踪到该辅助索引页已无可用空间
- Master Thead

&emsp;&emsp;第一种情况当辅助索引被读取到缓冲池中时，若执行select 查询操作，此时要检查Insert Buffer Bitmap 然后确认该辅助索引也是否有记录存放在B=树中，若有则将B+树中该页插入到辅助索引页中。可以看到改业多次的记录操作通过一次合并到原有的辅助页中。  
&emsp;&emsp; Insert Buffer Bitmap 用来追踪每个索引页的可用空间，并至少有1/32页的空间，若小于1/32则会强制进行一次合并操作
&emsp;&emsp; Master Thead每10s 进行一次Merge Insert BUffer 操作

### 2.6.2 两次写
&emsp;&emsp;当数据库发生宕机，如果发生写失效，可以哦通过重做日志进行恢复，重做日志中的记录是对页的无力操作，若页本身发生损坏，再对其重做没有意义。在应用重做日志之前，用户需要一个副本，，当写入失效时，先通过页的副本还原该页，在进行重做，这就是Double write。体系结构图如下：
![](https://github.com/ldj0816/reading-notes/blob/main/%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20210322202534.png)  

&emsp;&emsp;double write由两部分组成，一部分是InnoDB内存中的double write buffer，大小为2M，另一部分是物理磁盘上共享表空间的128个连续的Page，即2个区。其中120个用于批量写脏，另外8个用于Single Page Flush。做区分的原因是批量刷脏是后台线程做的，不影响前台线程。而Single page flush是用户线程发起的，需要尽快的刷脏并替换出一个空闲页出来。  
&emsp;&emsp;对于批量刷脏，每次找到一个可做flush的page，对其持有S lock，然后将该page拷贝到dblwr中，当dblwr满后者一次批量刷脏结束时，将dblwr中的page全部刷到ibdata中，注意这是同步写操作；然后再唤醒后台IO线程去写数据页。当后台IO线程完成写操作后，会去更新dblwr中的计数以腾出空间，释放block上的S锁，完成写入。  
&emsp;&emsp;对于Single Page Flush，则做的是同步写操作，在挑出一个可以刷脏的page后，先加入到dblwr中，刷到ibdata，然后写到用户表空间，完成后，会对该用户表空间做一次fsync操作。
&emsp;&emsp;Single Page Flush在buffer pool中free page不够时触发，通常由前台线程发起，由于每次single page flush都会导致一次fsync操作，在大并发负载下，如果大量线程去做flush，很显然会产生严重的性能下降。Percona在5.6版本中做了优化，可以选择由后台线程lru manager来做预刷，避免用户线程陷入其中。  
&emsp;&emsp;如果发生了极端情况（断电），InnoDB再次启动后，发现了一个Page数据已经损坏，那么此时就可以从double write buffer中进行数据恢复了  
&emsp;&emsp;触发数据缓冲池中的脏页进行刷新到data file的时候，并不直接写磁盘，而是会通过memcpy函数将脏页先复制到内存中的double write buffer，之后通过double write buffer再分两次、每次1MB顺序写入共享表空间的物理磁盘上。然后马上调用fsync函数，同步脏页进磁盘上。由于在这个过程中，double write页的存储时连续的，因此写入磁盘为顺序写，性能很高；完成double write后，再将脏页写入实际的各个表空间文件，这时写入就是离散的了。

### 2.6.3 自适应哈希
&emsp;&emsp; InnoDB 会监控表上各索引页的查询，若观察到建立哈希索引可以带来速度提升，则建立哈希索引，称之为自适应索引（AHI）。AHI通过缓冲池的B+树构造，因此建立速度很快，而且不需要对整张表构建索引。InnoDB存储引擎会自动根据访问的频率和模式来自动的为某系热点页建立哈希索引。  
&emsp;&emsp; AHI要求对这个页的访问模式必须是一样的。访问模式可以是一下情况：  
- where a = XXX  
- where a = xxx and b=xxx  
访问模式指查询条件一样，若交替进行两种查询，那么InndDB 存储引擎不会对该页构造AHI,此外AHI 还有如下要求：  
- 以该模式访问了100次  
- 页通过该模式访问了N次，其中 N = 页中记录* 1/16
&emsp;&emsp; InndDB 存储引擎官方文档显示，启用了AHI后，读写速度可提高2倍，辅助索引的连接性能可提高5倍。AHI 是数据库自优化的一个模式  
哈希索引只能搜索等值查询，不支持其他查询。默认AHI是开启的状态。
### 2.6.4 异步I/O  
提高数据库的刷盘性能。异步IO(Asynchronous IO,即AIO)。AIO的优势可以进行IO Merge操作，将多个IO 合并为一个IO。InnoDB 1.1X 开始，提供了内核级别的AIO支持，即Native AIO。因此编译该版本的Mysql 时，需要liebaio库的支持。  
&emsp;&emsp; 官方测试显示，启用Native AIO，恢复速度可以提高75%。在InnoDB中，read ahead方式的读取和脏页的刷新即磁盘的写入操作都是通过AIO完成的  
### 2.6.5 刷新邻接页（Flash Neighbor Page）  
&emsp;&emsp; 原理：当刷新一个脏页时，InnoDB 存储引擎会检测该页所在的区（event）的所有页，如果是脏页则一起刷新。  
&emsp;&emsp; 优势：AIO 可以将多个IO 合并为一个IO 操作，故在机械硬盘下优势显著，但是对于有超高IOPS的固态硬盘，可以关闭 
# 3 文件 
## 3.2 日志文件 
### 3.2.4 二进制文件 
&emsp;&emsp;binary log 记录了所有对mysql数据库执行更改的所有操作，但是不包括select和show ,若用户相看select和show 只能去看查询日志。 
二进制文件主要有以下作用： 
- 恢复：某些数据的恢复需要二进制文件
- 复制：主从同步
- 审计： 可通过binary log 中的信息进行审计，判断是否有注入攻击 
&emsp;&emsp; binary log 默认不启动，需要手动指定参数启动，启动后，整体性能会下降1%.但是恢复和复制，这个是完全可接受的 
配置文件中以下参数，影像中binary log 日志记录的信息和行为：
- **max_binlog_size**:指定了单个日志文件的最大值，超过该值，则产生新的二进制文件 
- **binlog_catche_size**:当使用事务表的存储引擎时，所有未被提交的二进制日志会被记录到一个缓存中，当该事物提交时，直接将缓冲中的二进制日志写入二进制日志文件中，缓冲区的大小由该参数控制，binlog_catche_size是基于会话的，因此不能设置过大，但当设置过小时，缓冲区的日志会写入一乐临时文件中。binlog_catche_use binlog_catche_disk_use 分别记录缓冲区使用次数和临时文件使用次数
- **sync_binlog**: sync_binlog=1 表示采用同步写磁盘的方式来写二进制 ，此时不使用缓冲区，由此会带来 数据库IO增大，此外，当事务commit之前，此时二进制文件会写入磁盘，此时数据库宕机，下次启动时该事物不会被回滚。可通过 innodb_support_xa 设置成1 解决 
- **binlog_do_db、binlog_ignore_db**：表示需要写入或忽略那些数据库的日志。默认为空 
- **binlog_format**:记录二进制日志的格式，动态参数，可设置成：  
STATEMENT: 记录的是日志的逻辑SQL语句 和5.1前版本一样，基于binary log 文件的复制，此复制有一定的要求，如在主服务器使用rand\uuid等都有可能导致主从不一致 此时事务级别可以设置成 REPEATABLE READ  
ROW: 记录表的行更改情况，STATEMENT下的复制问题得到解决，此时事务隔离级别可以设置成READ COMMITED
MIXED:STATEMENT、ROW的结合. 一般情况下使用STATEMENT，但是当存储引擎为NDB、使用UUID() USER()等不确定函数、使用了用户定义函数、临时表等时，会使用ROW   
&emsp;&emsp; binary log 日志文件查看必须通过 mysqlbinlog工具进行查看  
## 3.3 套接字文件
&emsp;&emsp; 套接字文件可由参数 socket控制，一般在 /tmp 目录下，名为mysql.sock. 命令：show variables like ‘socket’ 查看路径信息  
## 3.4 pid文件  
当mysql实例启动时，会将自己的进程ID写入一个文件中，文件名即为pid的文件，由参数pid_file控制，默认在数据库目录下，文件名为 主机名.pid  
## 3.5 表结构定义文件  
 因mysql 插件式存储引擎体系结构的关系，mysql存储是根据表进行的，每个表都有与之对应的文件以frm为后缀的文件。  
## 3.6 InnoDB 存储引擎文件  
以上都是mysql数据库本身的文件，和存储引擎无关，除此之外，每个存储引擎还有自己独有的文件，包括 redo log、表空间文件  
### 3.6.1 表空间文件  
Innodb 采用存储的数据按表空间存放的设计，默认配置下会有一个初始大小10M，名为ibdata1的文件，可通过innodb_data_file_path对其进行设置。设置该参数后，所有基于innodb的表的数据都会放在该共享空间中。innodb_file_per_table 若设置了这个参数，则会产生一个独立的表空间，命名规则：表名.ibd。但是单独的表空间仅存储该表的数据、索引和插入缓冲BITMAP等信息，其余还放在默认的表空间中。  
### 3.6.2 重做日志文件  
&emsp;&emsp; 默认情况下。innodb 数据目录下，会有两个名为ib_logfile0 和 ib_logfile1的文件，这两个文件准确的来说就是redo log file. 它记录了对于innodb存储引擎的事务日志  
&emsp;&emsp; 每个innodb 至少有一个重做日志组，每个组至少有两个文件。为了增加可靠性，可以设置多个镜像日志组，并放在不同的机器上。在日志组中，每个重做日志文件的大小一致，并以循环写入的方式运行，先写重做日志文件1，写到最后时，会切换到重做日志文件2,2写满时，会再切换到1中。  
&emsp;&emsp; redo log file 大小设置对innodb的性能有着非常大的影响，不能设置的太大，否则恢复时，可能需要很长的时间，另一方面不能设置太小，否则需要一个事务的日志需要多次切换重做日志文件，太小的话会频繁发生async checkpoint,导致性能抖动。  
记录事务日志和binary log 的区别：
1. binlog 会记录所有与mysql数据库有关的日志记录。redo log 只会记录innodb本身的事务日志  
2. 记录内容不同，binlog 记录的是关于一个事务的具体操作内容，即该事务的逻辑日志。而innodb的redolog 记录的是关于每个页的更改的物理情况；  
3. 写入时间不同，binlog 仅在事务提交前提交，即只写磁盘一次，无论该事务多大。在事务进行的过程中，却不断有 redo log entry 被写入到重做日志文件中。  
&emsp;&emsp; 写redo log file的操作不是直接写，而是先写入一个redo log buffer中，然后按照一定的条件顺序写入日志文件。从redo log buffer往往磁盘写入时，是按照512字节，也就是一个扇区的大小写入的。因为扇区是写入的最小单位，因此写入必定是成功的。  
# 4 表  
## 4.1 索引组织表  
&emsp;&emsp; 在innodb中，表都是根据主键顺序组织存放的，这种存储方式成为索引组织表。在innodb中，每个表都有一个主键。，若创建表没有显示的定义主键，则innodb会按照如下方式定义或创建主键：
* 判断表中是否有非空唯一索引，若有则该列为主键  有多个则选取第一个
* 若不符合上述条件，innodb存储引擎会自动创建一个6字节大小的指针。  
## 4.2 Innodb逻辑存储结构
所有数据都被存放在一个空间中，称之为表空间。表空间有由段（segment）、区(extent)、页（page）组成。 如下图所示：
![](https://github.com/ldj0816/reading-notes/blob/main/innodb%20%E9%80%BB%E8%BE%91%E5%AD%98%E5%82%A8%E7%BB%93%E6%9E%84.png?raw=true)  
### 4.2.1 表空间
表空间是innodb逻辑存储结构的最高层，所有数据都存放在表空间中，默认情况下只有一个表空间即ibdata1,当启用了参数innodb_file_per_table 则每张表内的数据都可以单出放到一个表空间内。但是每张表的表空间内存放的只是数据、索引和插入缓冲bitmap页，其他类数据，如回滚（undo）信息，插入缓冲索引页、系统事务信息，二次写缓冲（double writebuffer）等还是存放在原来的共享表空间内。因此即使开启了innodb_file_per_table 共享表空间还是不断增加其大小。  
### 4.2.2 段  
表空间由各个段组成，常见的又：数据段、索引段、回滚段等。索引段即为B+树的非索引节点  
### 4.2.3 区  
区是由连续页组成的空间，在任何情况下每个区的大小都为1M. 为了保证页的连续性，innodb 一次从磁盘申请4-5个区。在默认情况下，innodb页的大小为16kb,即一个区一共有64个连续的页。innodb_page_size可以调整页的大小，但是区的大小始终为1M.  
用户通过innodb_file_per_table后创建的表默认大小是96kb  
### 4.2.3 页  
页是innodb磁盘管理的最小单位，每个页默认16kb,可通过innodb_page_size可以调整页的大小，若修改完成，所有表中页的大小都相同，且不可再次修改后，常见的页有：数据页、undo页、系统页、事务数据页、插入缓冲位图页、插入缓冲空闲列表页，未压缩的二进制大对象页，压缩的二进制大对象页  
### 4.2.3 行  
innodb 存储引擎时面向列的，也就是数据按行存放的，每个页存放的的刚刚记录也是有硬性定义的，最多存放16kb/2-200 及7992行记录。  
## 4.3 Innodb逻辑存储结构  
innodb 存储引擎提供了Compact和Redundant两种格式来存放行记录  
### 4.3.1 Compact行记录格式  
  Compact是mysql 5.0引入的，目标是高效的存储数据。简单来说，一个页存放的行数据越多就越高效
|  |  |  |  |  |  |
| :-----| ----: | :----: | :----: | :----: | :----: |
| 变长字段长度列表  | NULL标志位 | 记录头部信息 | 列1数据 | 列2数据 | ..... |  

Compact行记录格式首部是一个非NULL的变长字节长度列表，并且是按照列的顺序逆序放置的  
### 4.3.2 Redundant行记录格式  
Redundant 是mysql 5.0版本之前innodb的行记录格式，是为了兼容之前的版本的页格式。记录格式如下：  
|  |  |  |  |  |  |  
| :-----| ----: | :----: | :----: | :----: | :----: |  
| 字段长度偏移列表  | 记录头部信息 | 列1数据 | 列2数据 | 列3数据 | ..... |  

Redundant行记录格式的首部是一个字段长度偏移列表，同样试按照列的顺序逆序放置。若列的长度小于255字节，用1字节表示，否则用2字节表示。  
### 4.3.3 行溢出数据  
Innodb 可以将一条记录中的某些数据存储在真正的数据页之外，一般BLOB LOB 这类的大对象类型会把数据存储在数据页面之外  
### 4.3.5 CHAR的行结构存储  
通常理解VARCHAR是存储变长长度的字符类型，CHAR是存储固长度的字符类类。但是在多字节字符集的情况下，CHAR和VARCHAR的实际存储基本上没啥区别，都是变长的  
## 4.4 InnoDB 数据页结构
