# 習題3--請選擇下列的任一個搜尋問題實作

* 《狼、羊、甘藍菜》過河的問題

程式碼以老師提供的程式範例進行修改，使用chatGPT輔助修改程式

不過大致上沒有太大的更動，所以以理解為主。

* 程式碼 .py
```
objs = ["people : ", "wolf : ", "sheep : ", "vegetable : "]
state = [0, 0, 0, 0]

def neighbors(s):
    side = s[0]
    next_states = []
    check_add(next_states, move(s, 0))
    for i in range(1, len(s)):
        if s[i] == side:
            check_add(next_states, move(s, i))
    return next_states

def check_add(next_states, s):
    if not is_dead(s):
        next_states.append(s)

def is_dead(s):
    if s[1] == s[2] and s[1] != s[0]:  # 狼吃羊
        return True
    if s[2] == s[3] and s[2] != s[0]:  # 羊吃菜
        return True
    return False

def move(s, obj):
    new_s = s.copy()
    side = s[0]
    another_side = 1 - side
    new_s[0] = another_side
    new_s[obj] = another_side
    return new_s

visited_map = {}

def visited(s):
    str_key = ''.join(map(str, s))
    return str_key in visited_map

def is_success(s):
    for i in range(len(s)):
        if s[i] == 0:
            return False
    return True

def state_to_str(s):
    str_state = ""
    for i in range(len(s)):
        str_state += objs[i] + str(s[i]) + " "
    return str_state

path = []

def print_path(path):
    for p in path:
        print(state_to_str(p))

def dfs(s):
    if visited(s):
        return
    path.append(s)
    if is_success(s):
        print("Success!")
        print_path(path)
        return
    visited_map[''.join(map(str, s))] = True
    neighbors_list = neighbors(s)
    for neighbor in neighbors_list:
        dfs(neighbor)
    path.pop()

dfs(state)
```

* 執行結果

![image](https://github.com/Vialbum/ai111b/assets/81508614/c484adc2-8ed8-447c-aec2-d6b9f2dba8b3)


### 參考

[《狼、羊、甘藍菜》過河的問題](https://github.com/ccc111b/py2cs/blob/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/02-%E6%90%9C%E5%B0%8B/Q2-river/%E7%BF%92%E9%A1%8C%EF%BC%9A%E3%80%8A%E7%8B%BC%E3%80%81%E7%BE%8A%E3%80%81%E7%94%98%E8%97%8D%E8%8F%9C%E3%80%8B%E9%81%8E%E6%B2%B3%E7%9A%84%E5%95%8F%E9%A1%8C.md)