# CPU0處理器
## CPU0架構圖

![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0.png)

hackCPU只有兩個暫存器 A 和 D，另外一個PC要操控必須用JUMP。
## CPU0 暫存器
> **CPU0有16個暫存器**
* R0是唯獨的，永遠都是0，這樣的好處是可以下降指令數量(像是Mov可以使用Add完成)
* R15是程式計數器(Program Counter)，紀錄目前執行到哪個指令
* R14是連結暫存器(Link Register)，當呼叫副程式(CALL)，PC會放一份在LR，在切回到主程式時(RET)，再把LR放到PC
* R13是堆疊指標(Stack Pointer Register)，push、pop指令就會把 SP+1或-1，移動堆疊最頂端
* R12是狀態暫存器(Status Word)，有兩個位元，用來存是不是0 (zr) 和是不是負的 (ng)
* 其他的都是通用暫存器
CPU0結構 = ALU +暫存器 + 控制單元 (所有處理器都有的基本元件)