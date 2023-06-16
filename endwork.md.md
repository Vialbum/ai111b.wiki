# 井字遊戲，跟電腦玩OOXX

* 此程式專案為他人創作，並非原創

這是一個跟電腦玩井字遊戲的小程式

使用強化學習(DQN)的方式訓練

### 程式簡介

棋盤：由左至右，由上到下，0~8

判斷勝負

```
def reward(state):  # return reward in current state
    board = [(0, 1, 2), (3, 4, 5), (6, 7, 8), (0, 3, 6), (1, 4, 7), (2, 5, 8), (0, 4, 8), (2, 4, 6)]
    for (a, b, c) in board:
        if state[a] != 0:
            if state[a] == state[b] == state[c] == 1:
                return 1
            if state[a] == state[b] == state[c] == 2:
                return -1
    return 0
```

繪製圖案(OX)

```
def cross(img, x, y):
    offset = 20
    distance = [(offset, offset),
                (offset, -1 * offset),
                (-1 * offset, -1 * offset),
                (-1 * offset, offset)]
    for ds in distance:
        cv2.line(img, (x, y), (x + ds[0], y + ds[1]), (255, 255, 255), 2)
```

滑鼠位置操作
```
def call_print(event, x, y, flags, param):
    if event == cv2.EVENT_LBUTTONDBLCLK:
        t = 0
        if x < 1 / 3 * weigh:
            if y < 1 / 3 * high:
                t = 0
            elif 1 / 3 * high < y < 2 / 3 * high:
                t = 3
            elif y > 2 / 3 * high:
                t = 6
        elif 1 / 3 * weigh < x < 2 / 3 * weigh:
            if y < 1 / 3 * high:
                t = 1
            elif 1 / 3 * high < y < 2 / 3 * high:
                t = 4
            elif y > 2 / 3 * high:
                t = 7
        elif x > 2 / 3 * weigh:
            if y < 1 / 3 * high:
                t = 2
            elif 1 / 3 * high < y < 2 / 3 * high:
                t = 5
            elif y > 2 / 3 * high:
                t = 8
        if param[0][t] == 2:
            pass
        else:
            cv2.circle(img, param[1][t], 50, (255, 255, 255), 3)
            param[0][t] = 2
            if 0 in board:
                postion = choose(param[0], qTable)
                board[postion] = 1
                cross(img, *locate[postion])
```

判斷勝負後改變圖案
```
            if reward(board) == 1:
                cv2.putText(img, "Computer Win", (150, 150), cv2.FONT_HERSHEY_COMPLEX, 1, (255, 255, 255), 2)
            elif reward(board) == -1:
                cv2.putText(img, "You Win", (150, 150), cv2.FONT_HERSHEY_COMPLEX, 1, (255, 255, 255), 2)
            elif not 0 in board:
                cv2.putText(img, "Tie", (150, 150), cv2.FONT_HERSHEY_COMPLEX, 1, (255, 255, 255), 2)
            cv2.imshow("test", img)
```

棋盤繪製

```
img = cv2.imread("black.png", 0)
high, weigh = img.shape
lines = [[(int(weigh / 3), 0), (int(weigh / 3), high)],
         [(int(weigh * 2 / 3), 0), (int(weigh * 2 / 3), high)],
         [(0, int(high / 3)), (weigh, int(high / 3))],
         [(0, int(high * 2 / 3)), (weigh, int(high * 2 / 3))]]

for x, y in lines:
    cv2.line(img, x, y, (255, 255, 255), 2)
```

電腦訓練與動作
```
def chooseMove(board, pool, player):  # return random position in space board
    temp = []
    for i in range(len(board)):
        if (board[i] == 0):
            temp.append(i)
    length = len(temp)
    return (temp[np.random.randint(0, length)])


def nextQvalue(board, pool, player):  # return all q-value in nextState for current state
    if (0 in board):
        value = []
        for i in range(len(board)):
            if (board[i] != 0):
                temp = board[:]
                temp[i] = player
                k = tuple(temp)
                value.append(pool[k])
        return value
    else:
        return [0, 0]


def feedBackQvalue(length, qTable, state):
    preState = state[:]
    while (length > 0):
        preState[p[length]] = 0
        qTable[tuple(preState)] = qTable[tuple(preState)] + 0.1 * (0.9 * qTable[tuple(state)] - qTable[tuple(preState)])
        state = preState[:]
        length -= 1
    return 0


while episode < 10000:
    episode += 1

    state = [0, 0, 0, 0, 0, 0, 0, 0, 0]
    p = []
    turn = 1
    while 0 in state:
        position = chooseMove(state, qTable, turn)  # return random position in space board
        p.append(position)  # recode path choose
        state[position] = turn
        if reward(state) == 1:
            if turn == 1:
                qTable[tuple(state)] = 1
            elif turn == 2:
                qTable[tuple(state)] = -1
            break
        elif turn == 1:
            turn = 2
            t = nextQvalue(state, qTable, turn)  # q-value
            expected = (0.9 * min(t) - qTable[tuple(state)])  # q-value
            qTable[tuple(state)] += 0.1 * expected  # q-value
        else:  # turn == 2
            turn = 1
            t = nextQvalue(state, qTable, turn)  # q-value
            expected = (0.9 * max(t) - qTable[tuple(state)])  # q-value
            qTable[tuple(state)] += 0.1 * expected  # q-value
    length = len(p) - 1
    k = feedBackQvalue(length, qTable, state)


def choose(board, pool):  # computer always to  choose maxQvalue position return
    k = -1000
    co = 0
    for i in range(len(board)):
        temp = board[:]
        if (board[i] == 0):
            temp[i] = 1
            if (pool[tuple(temp)] > k):
                k = pool[tuple(temp)]
                co = i
    return co


def cross(img, x, y):
    offset = 20
    distance = [(offset, offset),
                (offset, -1 * offset),
                (-1 * offset, -1 * offset),
                (-1 * offset, offset)]
    for ds in distance:
        cv2.line(img, (x, y), (x + ds[0], y + ds[1]), (255, 255, 255), 2)
```

執行測試

![image](https://github.com/Vialbum/ai111b/assets/81508614/54cc3b48-2713-488a-a043-642db02772b4)

* 此程式為簡單小程式，只能在自己的環境遊玩，更換後便要重新訓練

## 參考自：

[【Python AI】- AI 下棋訓練](https://www.youtube.com/watch?v=ESyTr-Ol-nY)
[完整程式碼連結](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbHd6QXF1bDFKVXdhUTdNREhPNkJPLUNlLWFpZ3xBQ3Jtc0tteGVRX0xfby03bl81ZFlrdmZ6QmtWZFlJNm5nQVVVa1ByVFo5bVJrSTAwTmJvcnVLLXI0NTF3ZDZmam5oZ2RGTjlyNEtXTThwYzdZb2xnaVBlUWNMLTZZNDhiM3RBQkNsWlVFTC1iYzdnRm9ONlAzbw&q=https%3A%2F%2Fgithub.com%2FkmolLin%2Fyt_code_share%2Ftree%2Fmaster%2Fdqnlearn&v=ESyTr-Ol-nY)