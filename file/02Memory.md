# Memory 功能

## 用途

在撰写新章节时，读取 Memory 获取前文关键信息，保持剧情连贯性和角色一致性。

## 存储位置

```
result/{小说名}_storage/memory.json
```

## Memory 内容结构

```json
{
  "novel_title": "小说标题",
  "current_volume": 0,
  "current_chapter": 4,
  "outline": {
    "volumes": [...],
    "total_chapters": 10
  },
  "characters": {
    "active": ["角色A", "角色B"],
    "by_chapter": {
      "chapter_0_0": ["主角", "艾琳"],
      "chapter_0_1": ["主角", "艾琳", "先知"]
    }
  },
  "worldbuilding": {
    "established_locations": ["星际理工学院", "地球"],
    "established_rules": ["代码即命运", "编程能力决定社会地位"]
  },
  "last_chapter": {
    "index": 3,
    "title": "上一章标题",
    "ending_summary": "上一章结尾的剧情概要",
    "ending_text": "上一章最后200字原文",
    "foreshadowing": ["伏笔A", "伏笔B"],
    "key_events": ["事件1", "事件2"]
  },
  "entities": {
    "characters": ["角色A", "角色B"],
    "locations": ["地点A", "地点B"],
    "organizations": ["组织A"],
    "events": ["事件A"]
  },
  "chapter_history": [
    {"index": 0, "title": "第一章", "summary": "..."},
    {"index": 1, "title": "第二章", "summary": "..."}
  ],
  "updated_at": "2026-04-14T12:00:00"
}
```

## Memory 读取时机

| 场景 | 读取内容 |
|------|---------|
| 撰写新章节前 | last_chapter（衔接上文） |
| 撰写新章节前 | characters.active（当前活跃角色） |
| 撰写新章节前 | worldbuilding（已建立的世界观） |
| 撰写新章节前 | entities（已出现的实体） |

## Memory 更新时机

| 操作 | 更新内容 |
|------|---------|
| 完成章节后 | current_chapter +1 |
| 完成章节后 | last_chapter（更新为刚完成的章节） |
| 完成章节后 | entities（合并本章新实体） |
| 完成章节后 | chapter_history（追加本章记录） |
| 完成章节后 | characters.by_chapter（追加本章角色） |

## 读取示例

撰写第5章前，读取 Memory：

```json
{
  "current_chapter": 4,
  "last_chapter": {
    "index": 3,
    "title": "星际风暴",
    "ending_summary": "SB用负载均衡防御抵挡了零的攻击",
    "ending_text": "三百道金色光芒从实验室中射向天空...",
    "foreshadowing": ["零会继续追踪"],
    "key_events": ["星际风暴", "负载均衡防御"]
  },
  "characters": {
    "active": ["SB", "艾琳", "先知", "铁斧"]
  },
  "entities": {
    "characters": ["SB", "艾琳", "先知", "铁斧", "零", "影子"],
    "locations": ["星际理工学院", "地球", "光束塔", "图书馆"],
    "organizations": ["星际理工学院"],
    "events": ["穿越事件", "算法挑战", "防火墙入侵", "星际风暴"]
  }
}
```

## 写入示例

第4章完成后，更新 Memory：

```json
{
  "current_chapter": 4,
  "last_chapter": {
    "index": 4,
    "title": "星际风暴",
    "ending_summary": "SB用分布式负载均衡成功防御零的先遣部队攻击",
    "ending_text": "三百道金色光芒从实验室中射向天空...",
    "foreshadowing": ["零的追踪升级", "地球可能有危险"],
    "key_events": ["星际风暴", "负载均衡防御", "零升级追踪"]
  },
  "chapter_history": [
    ...,
    {"index": 4, "title": "星际风暴", "summary": "SB用分布式负载均衡防御零的攻击"}
  ],
  "entities": {
    "characters": ["SB", "艾琳", "先知", "铁斧", "零", "影子"],
    "locations": ["星际理工学院", "地球", "光束塔"],
    "organizations": ["星际理工学院"],
    "events": ["穿越事件", "算法挑战", "防火墙入侵", "星际风暴", "零升级追踪"]
  }
}
```

## 使用流程

```
1. 开始撰写新章节
        ↓
2. 读取 memory.json
        ↓
3. 获取 last_chapter（衔接上文）
        ↓
4. 获取 characters.active（当前角色）
        ↓
5. 获取 entities（已建立的世界）
        ↓
6. 撰写本章内容
        ↓
7. 完成章节后
        ↓
8. 更新 memory.json
        ↓
9. 进入下一章
```
