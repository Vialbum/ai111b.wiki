# 習題1--請用爬山演算法找出回歸線

程式框架為老師給的程式碼，使用chatGPT輔助修改程式

* 程式碼
```
import matplotlib.pyplot as plt
import numpy as np


x = np.array([0, 1, 2, 3, 4], dtype=np.float32)
y = np.array([1.9, 3.1, 3.9, 5.0, 6.2], dtype=np.float32)


def predict(a, xt):
    return a[0] + a[1] * xt


def MSE(a, x, y):
    total = 0
    for i in range(len(x)):
        total += (y[i] - predict(a, x[i]))**2
    return total


def hill_climbing():
    p = [1, 1]  # 初始參數值
    best_loss = MSE(p, x, y)
    
    while True:
        neighbors = []
        losses = []
        
        # 產生鄰居解
        for i in range(len(p)):
            for delta in [-0.1, 0.1]:
                neighbor = p.copy()
                neighbor[i] += delta
                neighbors.append(neighbor)
                losses.append(MSE(neighbor, x, y))
        
        # 找到最好的鄰居解
        best_index = np.argmin(losses)
        if losses[best_index] >= best_loss:
            break
        
        # 更新參數值
        p = neighbors[best_index]
        best_loss = losses[best_index]
    
    return p


p = hill_climbing()

y_predicted = list(map(lambda t: p[0] + p[1] * t, x))
print('Optimized p:', p)
print('y_predicted=', y_predicted)

plt.plot(x, y, 'ro', label='Original data')
plt.plot(x, y_predicted, label='Fitted line')
plt.legend()
plt.show()
```

* 執行結果

![image](https://github.com/Vialbum/ai111b/assets/81508614/f27d2e5f-0265-4d2f-a018-5761590e2fe7)

## 參考

[維基百科:線性迴歸](https://zh.wikipedia.org/zh-tw/%E7%B7%9A%E6%80%A7%E5%9B%9E%E6%AD%B8)

[regression.py](https://github.com/ccc111b/py2cs/blob/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/A3-%E7%BF%92%E9%A1%8C/01-regression/regression.py)
