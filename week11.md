# 競爭情況 (Race Condition)
在多 Thread (或多 CPU) 的情況之下，兩個 thread 可以共用某些變數
當兩個 thread 同時修改一個變數時，這種修改會造成變數的值可能錯誤的情況
## 範例
![](https://github.com/Paouser/sp110b/raw/master/p.jpg)

這種情況並非只在多 CPU 的系統裡會發生，在單 CPU 的多線程系統裡也會發生
因為一個高階語言指令在翻譯成機器碼時，通常會變成很多個指令，這讓修改的動作無法在單一指令內完成
如果這些修改動作執行到一半的時候，線程被切換了，就會造成上述的競爭情況。
>**為了避免這樣的問題產生，一個可能的解決方法是採用鎖定 (lock) 的方式，當我們執行共用變數的修改時，先進行鎖定，讓其他的線程無法同時修改該變數**
## 競爭情況 範例
```html
#include <stdio.h>
#include <pthread.h>

#define LOOPS 100000
int counter = 0;

void *inc()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter + 1;
  }
}

void *dec()
{
  for (int i=0; i<LOOPS; i++) {
    counter = counter - 1;
  }
}


int main() 
{
  pthread_t thread1, thread2;

  pthread_create(&thread1, NULL, inc, NULL);
  pthread_create(&thread2, NULL, dec, NULL);

  pthread_join( thread1, NULL);
  pthread_join( thread2, NULL);
  printf("counter=%d\n", counter);
}
```
以上內容來自 [程式人月刊 陳鍾誠](https://medium.com/%E7%A8%8B%E5%BC%8F%E4%BA%BA%E6%9C%88%E5%88%8A/%E7%AB%B6%E7%88%AD%E6%83%85%E6%B3%81%E7%9A%84c%E8%AA%9E%E8%A8%80%E7%AF%84%E4%BE%8B-1a88df31c20e)

[home](https://github.com/Sakura01210/sp110b/wiki)