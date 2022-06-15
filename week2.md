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
組譯器 (Assembler) 能夠將組合語言轉換為目標代碼(機器語言或接近於機器語言的程式碼)。
在 Unix 系統中，組譯器的輸入為 .s 後綴的檔案，像是: foo.s 。
此外，組譯器還有一項非常重要的功能: 它可以將擴展指令轉為基礎指令。
## 基礎指令集
在談擴展指令集之前，我們先來了解一下指令集的定義。
指令集顧名思義代表著指令的集合， RISC-V 有多個基本指令集:
* RV32I
* RV32E
* RV64I
* RV128I
以 RV32I 指令集來看，該指令集一共有 47 個 32 位地址的指令集並且支持 32 個通用整數寄存器。
![](https://img-blog.csdnimg.cn/20200412222544930.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3E4NzY1MDc0NDc=,size_16,color_FFFFFF,t_70)

從上圖可以了解不同 Type 的指令如何利用 32 位元的空間，以 I-Type 來看:
* Bit 20 - Bit 31 用來表示立即數
* Bit 15 - Bit 19 表示 rs1 (Input 暫存器)
* Bit 12 - Bit 14 表示 funct (在確定指令屬於哪一個 Type 後，觀察 Funct 來判斷該指令是哪一個操作)
* Bit 7 - Bit 11 表示 rd (目標暫存器)
* Bit 0 - Bit 6 為 opcode (用於辨別 Type)

以 addi 指令為例，該指令會將 rs1 存放的數值加上立即數後將結果存放到 rd 中。I-Type 指令的 opcode 統一為 0010011，而 addi 的 funct3 為 000。
再以 xori 為例，該指令會將 rs1 存放的數值與立即數進行按位元的 xor 操作，完成後再將結果存放到 rd 中。而 xori 的 funct3 會是 100。
## 擴展指令集
談完基礎指令集後，再回到擴展指令集上面。
擴展指令集的誕生與人類賦予計算機的任務逐漸加重有很大的關係，像是在現代應用中，我們利用電腦處理音頻、影像的處理。縱使現代處理器具有極強的運算能力，但基礎指令一次也僅能處理一個數據，在處理 RGB 或是座標問題時就需要拆成多項指令才能完成任務。因此，勢必需要增加特殊指令處理這些問題，這些新增的指令便成 了擴展指令集。

由於 RISC-V 是屬於精減指令架構 (RISC) ，所以就連常見的乘除法操作也會透過擴展指令實作。

[home](https://github.com/Sakura01210/sp110b/wiki)