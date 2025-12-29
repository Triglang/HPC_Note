# HPC Note

## 体系结构

1. 冯诺依曼结构：主存 + 中央处理器单元 + 主存和CPU之间的互联结构

   * 冯诺依曼瓶颈：主存和CPU之间的分离带来的数据访问瓶颈

   <img src="HPC Note_img/image-20251221115311983.png" alt="image-20251221115311983" style="zoom:80%;" />

2. 进程：进程是操作系统进行资源分配和调度的基本单位，是程序的一个运行着的实例

   线程：线程是进程内的执行单元，是CPU调度和分派的基本单位

   <img src="HPC Note_img/image-20251221115530634.png" alt="image-20251221115530634" style="zoom:67%;" />

3. 时空局部性：（略）

4. 不同缓存层级：

   <img src="HPC Note_img/image-20251221115610714.png" alt="image-20251221115610714" style="zoom:67%;" />

5. 缓存一致性策略：

   * 写直达：写 cache 的同时写内存
   * 写回：将缓存标记为 dirty，在将缓存行替换回主存的时候写回

6. 主存-缓存映射方式：

   * 全相联映射：主存中的任意一个内存块可以映射到缓存中的任意一个缓存行
   * 直接映射：主存中的每个内存块只能映射到缓存中唯一一个固定的缓存行
   * $n$ 路组相联：主存中的每个内存块可以映射到缓存中固定的一组（包含n个缓存行），并在该组内任意放置
     * 当目标组已满时，需要设计替换算法

7. 虚拟存储器：它通过硬件和操作系统协作，为每个进程提供一个比实际物理内存大得多的、连续的虚拟地址空间。

   * 按需加载：只将当前活跃的程序段和数据保存在物理主存中
   * 交换机制：暂时不用的部分存放在交换空间（Swap Space，通常位于硬盘或SSD等辅助存储器上）

   页表：实现虚拟地址到物理地址的映射

8. TLB：在一个高速缓冲区中存储页表中的少量条目，以减少访问主存的开销

9. 流水线技术：流水线技术不仅适用于指令执行，同样可以应用于算术逻辑单元（ALU）的内部设计。

   例如：流水线加法

   <table rules="none" align="center">
   	<tr>
   		<td>
   			<center>
                   <img src="HPC Note_img/image-20251221001750094.png" alt="image-20251221001750094" style="zoom:50%;" />
   				<br/>
   			</center>
   		</td>
   		<td>
   			<center>
                   <img src="HPC Note_img/image-20251221001731908.png" alt="image-20251221001731908" style="zoom:50%;" />
   				<br/>
   			</center>
   		</td>
   	</tr>
   </table>

10. 多发射技术：

    * 静态多发射：在编译时分配不同功能单元
    * 动态多发射：在运行时分配不同功能单元（超标量）

    **==使用投机计算来利用多发射==**

11. 硬件多线程：硬件多线程是一种通过在单个处理器核心上维护多个线程的上下文状态，并在线程间快速切换来隐藏延迟、提高硬件利用率的并行技术。

    * 细粒度：处理器在每个指令之后都切换线程

      * 优点：能够隐藏任何单周期级别的停顿，几乎完全消除处理器空闲时间
      * 缺点：一个准备好执行一长串指令的线程，可能不得不为执行每一条指令而等待

    * 粗粒度：仅当线程因长延迟操作而停顿时，才切换到另一个线程。

      * 优点：允许单个线程连续执行多个周期，充分利用ILP
      * 缺点：在短阻塞操作的时候处理器可能会空闲，同时线程切换也可能导致延迟（切换决策造成的延迟）

    * 同步多线程（SMT）：在超标量处理器上，允许来自多个线程的指令在每个时钟周期内同时发射到不同的功能单元

      * 单个周期内可以发射来自不同线程的指令

      <img src="HPC Note_img/image-20251221004457552-17662984656325.png" alt="image-20251221004457552" style="zoom:67%;" />

12. SIMD：

    <img src="HPC Note_img/image-20251221004613893.png" alt="image-20251221004613893" style="zoom: 67%;" />

    SIMD 缺点：

    * 所有ALU都需要执行相同的指令，或保持空闲状态。
    * 在经典设计中，它们也必须同步运行。
    * 对大数据并行问题有效，但对其他类型更复杂的并行问题无效。

13. 交叉存储体

14. 共享内存系统

    <img src="HPC Note_img/image-20251221010159215.png" alt="image-20251221010159215" style="zoom:67%;" />

    * 统一内存访问（UMA）：每个CPU访问内存的时间是相同的

      <img src="HPC Note_img/image-20251221010228408.png" alt="image-20251221010228408" style="zoom:67%;" />

    * 非统一内存访问（NUMA）：每个CPU访问近端内存远快于远端内存

      <img src="HPC Note_img/image-20251221010249889.png" alt="image-20251221010249889" style="zoom:67%;" />

    * 分布式内存系统：

      * 由大量计算节点组成
      * 每个节点是独立的计算单元，通过通信网络拼接成整体

      <img src="HPC Note_img/image-20251221010607416.png" alt="image-20251221010607416" style="zoom:67%;" />

    * 混合内存系统：

      <img src="HPC Note_img/image-20251221010805249.png" alt="image-20251221010805249" style="zoom:67%;" />

15. 互联网络：

    * 共享内存互联（不懂）

      ![image-20251221011150467](HPC Note_img/image-20251221011150467.png)

    * 分布式内存互联

      * 直接互联：每个交换机都直接连接计算节点，然后交换机之间互联

        <img src="HPC Note_img/image-20251221011430434.png" alt="image-20251221011430434" style="zoom:67%;" />

      * 间接互联：交换机不一定会直接连接计算节点

        通常出现的间接互联模型：

        ![image-20251221012317961](HPC Note_img/image-20251221012317961.png)

        具体如下：

        <table rules="none" align="center">
        	<tr>
        		<td>
        			<center>
                        <img src="HPC Note_img/image-20251221012307306-17662980762112.png" alt="image-20251221012307306" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">Crossbar 互联</font>
        			</center>
        		</td>
        		<td>
        			<center>
                        <img src="HPC Note_img/image-20251221012407526-17662980523661.png" alt="image-20251221012407526" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">omega 网络</font>
        			</center>
        		</td>
        		<td>
        			<center>
        				<img src="HPC Note_img/image-20251221012519028-17662984147904.png" alt="image-20251221012519028" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">胖树</font>
        			</center>
        		</td>
        		<td>
        			<center>
        				<img src="HPC Note_img/image-20251221012702517-17662983982553.png" alt="image-20251221012702517" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">dragonfly 网络：多个交换机组、每个组间两两连接，一个组内通过普通网络互联</font>
        			</center>
        		</td>
        	</tr>
        </table>

      * 下面的不懂

        <table rules="none" align="center">
        	<tr>
        		<td>
        			<center>
                        <img src="HPC Note_img/image-20251221011629651.png" alt="image-20251221011629651" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">二分宽度：</font>
        			</center>
        		</td>
        		<td>
        			<center>
                        <img src="HPC Note_img/image-20251221011748144.png" alt="image-20251221011748144" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">带宽</font>
        			</center>
        		</td>
        		<td>
        			<center>
                        <img src="HPC Note_img/image-20251221012011356.png" alt="image-20251221012011356" style="zoom:67%;" />
        				<br/>
        				<font color="AAAAAA">超立方体</font>
        			</center>
        		</td>
        	</tr>
        </table>

16. HPC 网络技术：

    * 以太网
    * 无限带宽（InfiniBand）
    * 天河高速网

17. 延迟：从源开始传输数据到目标开始接收第一个字节之间经过的时间。

    带宽：目标在开始接收第一个字节后接收数据的速率。

    * ==数据传输时间 = 延迟 + $\frac{\text{数据长度（bytes）}}{\text{带宽}}$==

18. 多核系统中的缓存一致性协议：

    * 基于侦听的缓存一致性协议：所有处理器核心通过共享总线或广播网络互联，每个核心的缓存控制器监听总线上的所有内存事务。当检测到与自己缓存相关的操作（如其他核心的写入）时，采取相应行动（如无效化本地副本）
    * 基于目录的缓存一致性协议：维护一个记录每个缓存行状态和共享者信息的目录，仅与当前持有该缓存行副本的核心通信，避免广播

19. 并行程序中的 I/O：

    * stdin：默认情况下，只有主进程或主线程能够安全地从标准输入读取数据，其他进程/线程如果尝试读取 stdin，行为是未定义的，可能导致程序挂起、崩溃或读取到错误数据
    * stdout/stderr：所有进程/线程都可以向stdout和stderr写入数据
      * 由于不同线程/进程的输出可能以任意顺序混合，除了调试输出，我们一般只会让主线程/进程输出

20. 加速比：设核心数为 $P$，串行执行时间为 $T_{serial}$，并行执行时间为 $T_{parallel}$，则加速比为：
    $$
    Speedup(S) = \frac{T_{serial}}{T_{parallel}}
    $$
    效率为：
    $$
    E = \frac{S}{p} = \frac{T_{serial}}{p T_{parallel}}
    $$

21. 并行化：
    $$
    T_{parallel} = \frac {T_{parallizable}}{p} + T_{overhead}
    $$
    如下图所示：

    <img src="HPC Note_img/image-20251221112542979.png" alt="image-20251221112542979" style="zoom:50%;" />

    > 假设一个串行程序有 90% 可并行化，$T_{serial} = 20 s$，则并行化后：
    > $$
    > T_{parallel} = 0.9 \times \frac{T_{serial}}{p} + 0.1 \times T_{serial} = \frac{18}{p} + 2
    > $$

22. 强可扩展性测试：增加处理器数量但不改变问题规模

    弱可扩展性测试：按相同比例同时增加处理器数量和问题规模

    <img src="HPC Note_img/image-20251221113021602.png" alt="image-20251221113021602" style="zoom: 67%;" />

    <table rules="none" align="center">
    	<tr>
    		<td>
    			<center>
                    <img src="HPC Note_img/image-20251221113209973-17662990792796.png" alt="image-20251221113209973" style="zoom:67%;" />
    				<br/>
    				<font color="AAAAAA">强可扩展性测试例子</font>
    			</center>
    		</td>
    		<td>
    			<center>
                    <img src="HPC Note_img/image-20251221113221589-17662991095587.png" alt="image-20251221113221589" style="zoom:67%;" />
    				<br/>
    				<font color="AAAAAA">弱可扩展性测试例子</font>
    			</center>
    		</td>
    	</tr>
    </table>

23. Amdahl 定律：
    $$
    Speed = \frac{1}{s + \frac{p}{N}}
    $$

    * $s$：在单核运行时串行部分占总时间的占比
    * $p$：在单核运行时并行部分占总时间的占比
      * $p + s = 1$
    * $N$：处理器个数

24. 影响并行化的其他开销：

    * 线程/进程的创建
    * 共享数据的通信
    * 同步、额外计算的开销

25. Gustafson：串行部分的时间不会随着问题规模的增加而增加
    $$
    \begin{aligned}
    S_{\text{scaled}} &= \frac{T_1}{T_N} = \frac{s' + N \cdot p'}{s' + p'} \\[4pt]
    &= s' + N \cdot p' \qquad (\text{因为 } s'+p'=1) \\[4pt]
    &= N + (1 - N) \cdot s'
    \end{aligned}
    $$

    *  $s'$：程序串行部分在并行系统上执行的时间占总时间的比例
    * $p'$：程序可并行部分在并行系统上执行的时间占总时间的比例
    * $N$：处理器数量

    > 为简便起见，设总运行时间为 1，则  $s' + p' = 1$
    >
    > 在单处理器上完成该任务所需时间为 $T_1 = s' + N \cdot p'$

## MPI

1. `int MPI_Comm_size(MPI_Comm comm, int* comm_sz_p)`：获取指定通信域 `comm` 中所包含的进程总数

2. `int MPI_Comm_rank(MPI_Comm comm, int* my_rank_p)`：用于获取调用它的进程在指定通信域 `comm` 中的唯一标识符

3. `int MPI_Init(int* argc_p, char*** argv_p)`：初始化 MPI 并行环境

   * 由系统自动为所有进程分配唯一的进程编号和确定进程总数

4. `int MPI_Finalize(void)`：终止 MPI 并行环境

   * 清理 MPI 系统为当前程序分配的所有资源

5. `int MPI_Send(void* msg_buf_p, int msg_size, MPI_Datatype msg_type, int dest, int tag, MPI_Comm communicator)`

6. `int MPI_Recv(void* msg_buf_p, int buf_size, MPI_Datatype buf_type, int source, int tag, MPI_Comm communicator, MPI_Status* status_p)`

7. `int MPI_Get_count(MPI_Status* status_p, MPI_Datatype type, int* count_p)`：从 `count_p` 中获得实际接收到的数据量的大小

8. ```cpp
   int MPI_Reduce(
       void* input_data_p,  // 输入数据缓冲区（每个进程提供的数据）
       void* output_data_p,  // 输出数据缓冲区（仅目标进程有效）
       int count,   // 要归约的元素个数
       MPI_Datatype datatype, // 数据类型
       MPI_Op operator,   // 归约操作（如求和、求最大值）
       int dest_process,   // 目标进程的编号（谁接收结果）
       MPI_Comm comm       // 通信域
   );
   ```

   * 当 count > 1 时，将 input_data_p 的第 i 个索引的值规约到 output_data_p 的第 i 个索引里

9. `int MPI_Allreduce(void* input_data_p, void* output_data_p, int count, MPI_Datatype datatype, MPI_Op operator, MPI_Comm comm)`

   * 没有 dest_process，所有进程都要规约

10. `int MPI_Bcast(void* data_p, int count, MPI_Datatype datatype, int source_proc, MPI_Comm comm)`：从 `source_proc` 的 `data_p` 将 `count` 个数据广播到其它所有进程的 `data_p` 中

11. `int MPI_Scatter(void* send_buf_p, int send_count, MPI_Datatype send_type, void* recv_buf_p, int recv_count, MPI_Datatype recv_type, int src_proc, MPI_Comm comm)`：从 src_proc 将数据分发到其他进程

    * 经典的使用方法中，send_count = recv_count，send_type = recv_type

12. `int MPI_Gather(void* send_buf_p, int send_count, MPI_Datatype send_type, void* recv_buf_p, int recv_count, MPI_Datatype recv_type, int dest_proc, MPI_Comm comm)`

13. `int MPI_Allgather(void* send_buf_p, int send_count, MPI_Datatype send_type, void* recv_buf_p, int recv_count, MPI_Datatype recv_type, MPI_Comm comm)`：所有进程都获得 gather 后的数据

14. `double MPI_Wtime(void)`：返回调用进程的总运行时间

    * MPI 多进程运行时，不同进程返回不同值

15. `int MPI_Barrier(MPI_Comm comm)`：comm 中的所有进程进行同步

16. `int MPI_Ssend(void* msg_buf_p, int msg_size, MPI_Datatype msg_type, int dest, int tag, MPI_Comm communicator)`：和 MPI_Send 相比，它在数据量少的时候也要求握手才能发送数据

17. `int MPI_Sendrecv(void* send_buf_p, int send_buf_size, MPI_Datatype send_buf_type, int dest, int send_tag, void* recv_buf_p, int recv_buf_size, MPI_Datatype recv_buf_type, int source, int recv_tag, MPI_Comm communicator, MPI_Status* status_p)`：同时执行发送和接收操作，避免死锁

****

1. `int MPI_Type_create_struct(int count, int array_of_blocklengths[], MPI_Aint array_of_displacements[], MPI_Datatype array_of_types[], MPI_Datatype *new_type_p)`：构建一个由不同 MPI 基本类型的个体元素组成的派生数据类型

2. `int MPI_Get_address(void* location_p, MPI_Aint* address_p)`：返回参数所引用的内存位置的地址

3. `int MPI_Type_commit(MPI_Datatype* new_mpi_t_p)`：提交该类型用于通信，允许 MPI 实现优化其内部表示以便在通信函数中使用

4. `int MPI_Type_free(MPI_Datatype* old_mpi_t_p)`：当使用完新的类型后，是否它占用的额外内存空间

5. 示例程序：

   ```c++
   typedef struct {
       double x[3];
       float vel;
       int id;
   } Particle;
   
   void Build_mpi_type(
       Particle& dummy,
       MPI_Datatype& MPI_Particle
   )
   {
       int          blocklengths[3] = {3, 1, 1};
       MPI_Datatype types[3] = {MPI_DOUBLE, MPI_FLOAT, MPI_INT};
       MPI_Aint     displacements[3];
           
       MPI_Aint base_address;
       MPI_Get_address(&dummy, &base_address);
   
       MPI_Get_address(&dummy.x, &displacements[0]);
       MPI_Get_address(&dummy.vel, &displacements[1]);
       MPI_Get_address(&dummy.id, &displacements[2]);
   
       for(int i = 0; i < 3; i++)
           displacements[i] = MPI_Aint_diff(displacements[i], base_address);
   
       MPI_Type_create_struct(3, blocklengths, displacements, types, &MPI_Particle);
       MPI_Type_commit(&MPI_Particle);
   }
   
   void Free_mpi_type(MPI_Datatype& MPI_Particle)
   {
       MPI_Type_free(&MPI_Particle);
   }
   ```

6. `int MPI_Type_contiguous(int count, MPI_Datatype datatype, MPI_Datatype* newtype)`：count 个相同的 MPI_Datatype 形成的一个连续块

7. `int MPI_Type_vector(int count, int blocklength, int stride, MPI_Datatype oldtype, MPI_Datatype* newtype)`：以 stride 为步长，将 count 个长度为 blocklength 的数据类型相同的块组合成一个数据类型

   ![image-20251224115430850](HPC Note_img/image-20251224115430850.png)

8. `int MPI_Type_indexed(int count, int blocklengths[], int displacements[], MPI_Datatype datatype, MPI_Datatype* newtype)`

   ![image-20251224115533914](HPC Note_img/image-20251224115533914.png)

9. `int MPI_Type_create_subarray(int ndims, int sizes[], int subsizes[], int starts[], int order, MPI_Datatype datatype, MPI_Datatype *newtype)`

   ![image-20251224120840016](HPC Note_img/image-20251224120840016.png)

   

****

1. `MPI_COMM_WORLD`：包含所有进程的通信子

2. MPI 预定义的 Data types：

   | MPI datatype         | C datatype             |
   | -------------------- | ---------------------- |
   | `MPI_CHAR`           | `signed char`          |
   | `MPI_SHORT`          | `signed short int`     |
   | `MPI_INT`            | `signed int`           |
   | `MPI_LONG`           | `signed long int`      |
   | `MPI_LONG_LONG`      | `signed long long int` |
   | `MPI_UNSIGNED_CHAR`  | `unsigned char`        |
   | `MPI_UNSIGNED_SHORT` | `unsigned short int`   |
   | `MPI_UNSIGNED`       | `unsigned int`         |
   | `MPI_UNSIGNED_LONG`  | `unsigned long int`    |
   | `MPI_FLOAT`          | `float`                |
   | `MPI_DOUBLE`         | `double`               |
   | `MPI_LONG_DOUBLE`    | `long double`          |
   | `MPI_BYTE`           |                        |
   | `MPI_PACKED`         |                        |

3. MPI 预定义的规约操作

   | Operation    | Meaning            |
   | ------------ | ------------------ |
   | `MPI_MAX`    | 最大值             |
   | `MPI_MIN`    | 最小值             |
   | `MPI_SUM`    | 求和               |
   | `MPI_PROD`   | 求积               |
   | `MPI_LAND`   | 逻辑与             |
   | `MPI_BAND`   | 按位与             |
   | `MPI_LOR`    | 逻辑或             |
   | `MPI_BOR`    | 按位或             |
   | `MPI_LXOR`   | 逻辑异或           |
   | `MPI_BXOR`   | 按位异或           |
   | `MPI_MAXLOC` | 最大值及其所在位置 |
   | `MPI_MINLOC` | 最小值及其所在位置 |

****

1. 用 mpi 编译程序：`mpicc -g -Wall -o mpi_hello mpi_hello.c`

2. 用 mpi 运行程序：`mpiexec -n 4 ./mpi_hello`

3. 通信子/通信域：一个可以互相发送消息的进程集合

   * `MPI_Init` 定义了一个包含所有进程的通信子

4. MPI Datatypes：

   1. MPI 预定义的数据类型
   2. 连续数组
   3. 定步长数组
   4. 索引块数组
   5. 任意结构

5. MPI Tags：消息会伴随标签一起发送，用于辅助接收进程识别正确的消息，接收端会对指定标签对消息进行筛选

   * 也可用 `MPI_ANY_TAG` 作为标签不进行筛选

6. 消息的接收者可以在事先不知道的情况下接收消息：

   * 不知道消息的发送者
   * 不知道消息的数据量（`MPI_ANY_SOURCE`）
   * 不知道消息的标签（`MPI_ANY_TAG`）

7. `MPI_Status`：

   * `status.MPI_SOURCE`：发送这条消息的进程的 Rank
   * `status.MPI_TAG`：接收到的这条消息的标签
   * `status.MPI_ERROR`：与此操作相关的错误代码

8. 注意：大部分 MPI 实现只允许主进程获得 stdin

9. MPI_reduce 的示例实现：

   <table rules="none" align="center">
   	<tr>
   		<td>
   			<center>
                   <img src="HPC Note_img/image-20251224022801290.png" alt="image-20251224022801290" style="zoom:100%;" />
   				<br/>
   			</center>
   		</td>
   		<td>
   			<center>
                   <img src="HPC Note_img/image-20251224022812751.png" alt="image-20251224022812751" style="zoom:100%;" />
   				<br/>
   			</center>
   		</td>
   	</tr>
   </table>

10. 集合通信 vs. 点对点通信

    集合通信：

    * 要求通信子中的所有进程都调用相同的集合通信函数
    * 在 MPI_Reduce 中，`output_data_p` 参数只在 dest_process 中起作用
    * 集合通信不使用标签，它们仅通过调用顺序进行匹配

    点对点通信：基于标签和通信器进行匹配

11. MPI_Allreduce 的示例实现

    <table rules="none" align="center">
    	<tr>
    		<td>
    			<center>
                    <img src="HPC Note_img/image-20251224022919656.png" alt="image-20251224022919656" style="zoom:100%;" />
    				<br/>
    			</center>
    		</td>
    		<td>
    			<center>
                    <img src="HPC Note_img/image-20251224023032828.png" alt="image-20251224023032828" style="zoom:100%;" />
    				<br/>
    			</center>
    		</td>
    	</tr>
    </table>

12. MPI_Bcast 的示例实现

    ![image-20251224023509699](HPC Note_img/image-20251224023509699.png)

13. All_Gather 的示例实现

    环算法：在时刻 $t$：将时刻 $t-1$ 收到的数据发送给右侧进程，并从左侧进程接收新数据。在时刻 $0$：发送自己的原始数据。

    ![image-20251224105852234](HPC Note_img/image-20251224105852234.png)

    * $T_{ring} = α (p − 1) + β n (p − 1) / p $
      * $\alpha$：延迟
      * $\beta$：传输单字节所需时间
      * $n$：所有进程的数据总字节数
      * $p$：进程数

    规约算法：

    ![image-20251224110727606](HPC Note_img/image-20251224110727606.png)

    * $T_{rec-dbl} = \alpha \lg(p) + \beta n (p - 1) / p$

15. 上述集合通信的算法图示：

    ![image-20251224023242072](HPC Note_img/image-20251224023242072.png)

    ![image-20251224023252087](HPC Note_img/image-20251224023252087.png)

    ![image-20251224023300187](HPC Note_img/image-20251224023300187.png)
    
15. MPI_Type_create_struct 与 C 结构体不同，允许数据是不连续存放的

    ![image-20251224114656671](HPC Note_img/image-20251224114656671.png)

16. MPI 派生数据类型的问题：由于结构体的数据常常需要满足对齐规则，在许多情况下，所有结构成员都根据最大的变量进行填充。

    ![image-20251228011454634](HPC Note_img/image-20251228011454634.png)

    当我们只想发送 b 和 c 时，调用 MPI_Send 会发送的数据为：

    ![image-20251228011525595](HPC Note_img/image-20251228011525595.png)

17. 下面不懂：

    ![image-20251228012220563](HPC Note_img/image-20251228012220563.png)

18. MPI_Send 的两种机制：

    - 若消息较小，可直接将其复制到 MPI 管理的缓冲区并立即返回（eager 模式，例如 ≤ 16 KB）。  
    - 若消息较大，则需阻塞，直到对方调用 `MPI_Recv` 开始接收（rendezvous 模式，例如 > 16 KB）。

19. 死锁

    ![image-20251228014143153](HPC Note_img/image-20251228014143153.png)

    两个进程都会执行阻塞发送，都在互相等待对方发起接收信号

    解决方案：

    1. ![image-20251228014242772](HPC Note_img/image-20251228014242772.png)

    2. ![image-20251228014251153](HPC Note_img/image-20251228014251153.png)

    3. 提供一块空间作为缓冲区

       ![image-20251228014504628](HPC Note_img/image-20251228014504628.png)

    4. ![image-20251228014511096](HPC Note_img/image-20251228014511096.png)

20. 非阻塞操作理解返回一个句柄：

    ![image-20251228015716985](HPC Note_img/image-20251228015716985.png)

    ![image-20251228015826238](HPC Note_img/image-20251228015826238.png)

    

## pthread

1. 编译：`gcc -g -Wall -o pth_hello pth_hello.c -lpthread`
   * 要加上 `lpthread` 链接 pthreads 库

## openmp

## GPU