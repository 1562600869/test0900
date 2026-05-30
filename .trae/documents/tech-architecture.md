## 1. 架构设计

```mermaid
flowchart TB
    subgraph "前端层"
        "HTML 结构" --> "CSS 样式"
        "CSS 样式" --> "JS 逻辑"
    end
    subgraph "数据层"
        "localStorage" 
    end
    "JS 逻辑" --> "localStorage"
    "localStorage" --> "JS 逻辑"
```

纯前端单页应用，无后端服务。HTML/CSS/JS 全部内联于一个 index.html 文件中，数据持久化依赖浏览器 localStorage。

## 2. 技术说明

- **前端**：纯原生 HTML5 + CSS3 + JavaScript（ES6+），零依赖
- **构建工具**：无，直接打开 index.html 运行
- **后端**：无
- **数据库**：localStorage（键名 `catan_games`）

## 3. 路由定义

单页应用，使用 Tab 切换替代路由：

| Tab 名称 | 功能 |
|----------|------|
| 对局记录 | 录入表单 + 历史列表 |
| 得分走势 | Canvas 折线图 |
| 玩家战绩 | 战绩统计面板 |

## 4. API 定义

无后端 API。前端通过以下函数操作数据：

| 函数 | 说明 |
|------|------|
| `saveGame(game)` | 保存一局记录到 localStorage |
| `loadGames()` | 读取所有对局记录 |
| `deleteLastGame()` | 删除最后一局 |
| `getPlayerStats(name)` | 获取指定玩家战绩统计 |
| `getRecentGames(n)` | 获取最近 n 局记录 |

## 5. 服务器架构

不适用

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    "Game" {
        string id PK
        string date
        number duration
        array players
    }
    "PlayerResult" {
        string name
        number score
        boolean isWinner
    }
    "Game" ||--|{ "PlayerResult" : "contains"
```

### 6.2 数据定义语言

localStorage 键 `catan_games` 存储结构：

```json
[
  {
    "id": "uuid-string",
    "date": "2026-05-30",
    "duration": 90,
    "players": [
      { "name": "Alice", "score": 10, "isWinner": true },
      { "name": "Bob", "score": 8, "isWinner": false },
      { "name": "Charlie", "score": 6, "isWinner": false }
    ]
  }
]
```

字段说明：
- `id`：唯一标识，使用 `Date.now()` + 随机数生成
- `date`：游戏日期，格式 YYYY-MM-DD
- `duration`：游戏时长（分钟）
- `players`：玩家结果数组，2-4 人
- `players[].name`：玩家名称
- `players[].score`：最终得分
- `players[].isWinner`：是否为胜者（得分最高者）
