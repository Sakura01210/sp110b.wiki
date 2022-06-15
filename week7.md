## C函式庫

```c
sudo apt install libgsl-dev
sudo apt-get install libblas-dev
gcc svd1.c -o svd1 -lgsl -lblas
./svd1
```

```
yum install gsl-devel
yum install libblas-devel  // 對矩陣處理

yum install sqlite-devel  // 使用資料庫

```

> 可以使用yum search 指令查找相關套件

如果使用MSYS2 安裝，使用`pacman -S libgsl-dev`



在寫很多網站或是底層的東西時，可以使用C，就可以讓速度大大提升

## Make 簡介
在軟體開發中，make 是一個工具程式，經由讀取一個叫做 makefile 的檔案，自動化建構軟體。

編譯小型程式可用簡單的命令編譯或 shell script 編譯，但當程式很大且包含大量標頭檔和函式庫時，就需要使用 makefile。makefile 會將程式分成好幾個模組，根據裡面的目標 (target)、規則 (rule) 和檔案的修改時間進行判斷哪些需要重新編譯，可以省去大量重複編譯的時間，這在大型程式中尤為有用。

另外，在閱讀大型程式碼時除了 Readme 檔案，Makefile 也能對整體架構有不錯的詮釋，先閱讀 makefile 是掌握程式碼架構一個良好的策略。

![](https://3.bp.blogspot.com/-2SFlGeX3Z6Q/Wkyk8rrWNgI/AAAAAAABXNo/HMJXuz2d3yMXg_XCogN0CEukJZ5XBnXqgCPcBGAYYCw/s640/1_vD8NXX1GkZ4ABJdxwvNMtw.png)

一個常見 makefile 大致的樣式圖。
## Make 的工作流程
一般來說，當我們輸入 make 命令，會執行以下內容：

1.make 會在當前目錄下按順序找尋文件名為 GNUmakefile、makefile 或 Makefile 的文件。

2.在 makefile 文件中的找到第一個目標文件（target），並把這個文件作為最終的目標文件。

3.如果沒找到或目標文件所依賴的文件，或修改時間要比目標文件新，則 make 將執行後面所定義的命令來生成這個文件，如此遞迴下去找到文件彼此的依賴關係，直到最終編譯出第一個目標文件。

如果最後被依賴的文件找不到，那麼 make 就會直接退出並報錯，而對於所定義的命令的錯誤或是編譯不成功，make 不予理會。
## Makefile 主要內容
Makefile 裡主要包含了五個東西：顯式規則、隱式規則、變量定義、文件指示和註釋。

* 顯式規則：顯式規則表示如何生成一個或多個目標文件。
* 隱式規則：比較簡略地書寫 Makefile 規則，例如規則中有 .o 文件，make 會自動的把 .c 文件也加入依賴關係中。
* 變數定義：類似 C 語言中的 define，定義的變數都會置換到引用位置上。
* 文件指示：
  * 類似 C 語言中的 include，一個 Makefile 中引用另一個 Makefile，如 include makefile.inc。
  * 類似 C 語言中的 預編譯 #if，根據某些情況指定 Makefile 中的有效部分。
* 註釋與換行：Makefile 中只有行註釋，用 # 符號；換行則是使用 \ 符號 。
## Makefile寫法
```html
$@ : 該規則的目標文件 (Target file)
$* : 代表 targets 所指定的檔案，但不包含副檔名
$< : 依賴文件列表中的第一個依賴文件 (Dependencies file)
$^ : 依賴文件列表中的所有依賴文件
$? : 依賴文件列表中新於目標文件的文件列表
?= 語法 : 若變數未定義，則替它指定新的值。
:= 語法 : make 會將整個 Makefile 展開後，再決定變數的值。
```
```html
CC := gcc  # 如果有定義了就執行
CFLAGS = -std=c99 -O0
TARGET = run  # 宣告變數，要使用需要加上$()

all: $(TARGET)  # all是make 指令下來第一個執行的目標，觸發 $(TARGET)

$(TARGET): sum.c main.c  # $^ 是 sum.c 和 main.c， $@ 是 TARGET
	$(CC) $(CFLAGS) $^ -o $@  # 執行指令 gcc -std=c99 -O0 sum.c main.c -o run

clean:  # 呼叫 make clean 就會清除所有執行檔案
	rm -f *.o *.exe $(TARGET) 
```
```html
CC := gcc
AR := ar
CFLAGS = -std=c99 -O0
TARGET = run
LIB = libstat.a

all: $(TARGET)

# $(TARGET) 觸發 $(LIB) 和 main.o
$(TARGET): $(LIB) main.o
	$(CC) $(CFLAGS) $^ -L ./ -lstat -o $@  # -L是gcc指令，連結函式庫

# $(LIB) 觸發 sum.o
$(LIB): sum.o
	$(AR) -r $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# 上面的執行結果
# gcc -std=c99 -O0 -c sum.c -o sum.o
# ar -r libstat.a sum.o
# ar: creating libstat.a
# gcc -std=c99 -O0 -c main.c -o main.o
# gcc -std=c99 -O0 libstat.a main.o -L ./ -lstat -o run

clean:
	rm -f *.o *.a *.exe $(TARGET)
```
[參考網站](https://mropengate.blogspot.com/2018/01/makefile.html)

[home](https://github.com/Sakura01210/sp110b/wiki)