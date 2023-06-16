# 習題2--請尋找旅行推銷員問題的一個好的解

由於無法理解《對一個 circle 取兩個點，然後將其夾住的鏈翻轉過來》的方式。
同時也想不出更好的方法，所以先以swap進行簡單優化

程式碼以老師提供的程式範例進行修改，使用chatGPT輔助修改程式

* 程式碼 .py

```
import random

xy = [(0,0), (1,0), (2,0), 
      (3,0), (3,1), (3,2), 
      (3,3), (2,3), (1,3), 
      (0,3), (0,2), (0,1)]
s0 = [1,2,3,4,5,6,7,8,9,10,11,0]
s = s0.copy()
random.shuffle(s) 

def distance(a, b):
    dx = a[0] - b[0]
    dy = a[1] - b[1]
    return (dx*dx + dy*dy) ** 0.5

def circle_length(s):
    d = 0.0
    n = len(s)
    for i in range(n):
        d += distance(xy[s[i]], xy[s[(i + 1) % n]])
    return d

def swap(s, i, j):
    s[i], s[j] = s[j], s[i]

def optimize(s):
    n = len(s)
    best_length = circle_length(s)
    
    for i in range(n):
        for j in range(i+1, n):
            swap(s, i, j)
            new_length = circle_length(s)
            
            if new_length < best_length:
                best_length = new_length
            else:
                swap(s, i, j)  # 若交換後路徑長度沒有改善，還原交換
            
    return s

s_optimized = optimize(s)

print('Original s:', s)
print('circle_length(s) =', circle_length(s))
print('Optimized s:', s_optimized)
print('circle_length(s_optimized) =', circle_length(s_optimized))
```

* 範例的執行結果

![image](https://github.com/Vialbum/ai111b/assets/81508614/51d77c7a-d09d-4cdb-affb-be4a86b1e6f8)

* 修改後的執行結果

![image](https://github.com/Vialbum/ai111b/assets/81508614/8e614f30-2b85-4e7d-9945-42f271b1243b)


### 參考

[03-人工智慧/01-優化/06-旅行推銷員問題/](https://github.com/ccc111b/py2cs/tree/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/01-%E5%84%AA%E5%8C%96/06-%E6%97%85%E8%A1%8C%E6%8E%A8%E9%8A%B7%E5%93%A1%E5%95%8F%E9%A1%8C)