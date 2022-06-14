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
## CPU0 指令集
* 載入儲存: LD, ST, LDB, ...，一個word 4 bytes(32bits)
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E8%BC%89%E5%85%A5%E5%84%B2%E5%AD%98.png)
* 運算指令: ADD, SUB, XOR, SHL, ROL, ...，C語言沒有支援左旋右璇的功能，需要自己寫
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E9%81%8B%E7%AE%97%E6%8C%87%E4%BB%A4.png)
* 跳躍指令: JMP, JGT, JGE, ...，執行過一次CALL跳到副程式還要再進副程式(函數...)，要把LR丟到堆疊裡面，不然會回不去主程式

![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E8%B7%B3%E8%BA%8D%E6%8C%87%E4%BB%A4.png)
* 堆疊指令: PUSH, POP, ... ， -4是因為一個word佔4 bytes
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E5%A0%86%E7%96%8A%E6%8C%87%E4%BB%A4.png)
