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
* 跳躍指令: JMP, JGT, JGE, ...，執行過一次CALL跳到副程式還要再進副程式，要把LR丟到堆疊裡面，不然會回不去主程式
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E8%B7%B3%E8%BA%8D%E6%8C%87%E4%BB%A4.png)
* 堆疊指令: PUSH, POP, ... ， -4是因為一個word佔4 bytes
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E5%A0%86%E7%96%8A%E6%8C%87%E4%BB%A4.png)
## CPU0指令格式
* A型的C只能表示 +2048 ~ -2047，暫存器有3個

* L型的C可以表示 +32768 ~ -32767，暫存器有2個

* J型的C可以表示 +(2^23) ~ -(2^23-1)，沒有暫存器
![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E6%8C%87%E4%BB%A4%E6%A0%BC%E5%BC%8F.png)
## CPU0 狀態暫存器
現在很多硬體都會保留位元，而且通常在好幾代以後會用到保留位元，像Ascii使用8bytes，但它只有用7bytes。

BIG5在把中文加入系統中時，就有用到第8個byte，表示中文的前部分，後面8bytes表示後部分，這樣一共可以表達3萬多個字符((256-128)*256)，足以把常用的中文紀錄了!

![](https://github.com/stereomp3/sp110b/raw/master/note/picture/CPU0%E7%8B%80%E6%85%8B%E6%9A%AB%E5%AD%98%E5%99%A8.png)

處理器模式現在處裡器基本都有，像RISC-V就有3種模式
## CPU0的程式執行
>**程式運作的過程中，指令會一個一個被提取後執行，直到跳躍指令出現為止**

>**一個指令執行包含下面主要的三階段**

1.提取: 由PC決定提取哪個指令，提取完馬上 PC+4
2.解碼
3.執行: 會存取記憶體

![](https://github.com/stereomp3/sp110b/raw/master/note/picture/%E6%8C%87%E4%BB%A4%E6%8F%90%E5%8F%96.png)

在做IO時雖然CPU基本上沒甚麼用到，但是會影響到時脈，存取記憶體一定比存取IO還快，所以匯流排(主機板)的設計其實非常難
>**組合語言**
* 現在能學的組合語言應該是RISK-V和x86，不過這東西變換太快了，以後會用的組合語言通常都不是現在學的
* CPU0的架構和內容可以看[系統程式 -- 第三章 組合語言](https://www.slideshare.net/ccckmit/3-73472890)，課程到後面會講RISK-V和x86
# 組譯器