## v2

### 项目相关
mark-items

#### 新建项目
    POST /api/v2/mark-items

Auth

有新建项目的权限.

Input

Name | Type | Description
---- | ---- | ------
name | string | 项目名称
desc | string | 项目描述
grading | string | 评分标准

```
{
  "name": "测试项目",
  "desc": "项目描述内容",
  "grading": "评分标准"
}
```

Response

> Status: 201 Created

```
{
  "error": 0,
  "result": {
    "id": 1
  }
}
```

#### 修改项目

    PUT /api/v2/mark-items/:id

Auth

有修改项目的权限.

Input

Name | Type | Description
---- | ---- | ------
name | string | 项目名称
desc | string | 项目描述
grading | string | 评分标准
```
{
  "name": "测试项目",
  "desc": "项目描述内容",
  "grading": "评分标准"
}
```

Response

> Status: 204 No Content

#### 删除项目
    DELETE /api/v2/mark-items/:id

Auth

有删除项目的权限.

Response

> Status: 204 No Content

#### 查看单一项目
    GET /api/v2/mark-items/:id

Auth

有查看单一项目的权限.

Response

> Status: 204 No Content

#### 查询已有项目列表
    GET /api/v2/mark-items

Response

```
{
  "error": 0,
  "result": [{
    "id": 1,
    "name": "项目名称",
    "desc": "项目描述",
    "grading": "评分标准"
  }]
}
```

---

### 任务相关

#### 新建任务

    POST /api/v2/marks

Input

Name | Type | Description
---- | ---- | ------
title | string | 任务标题
players | array | 被考核人
items | object | 考核项目
:itemId | key | 项目 ID, 如以下示例中的 `"1"`
score | number | 项目分值
markers | array | 评分人

```
{
  "title": "任务标题",
  "players": [
    {
      "emplId": "456",
      "name": "李四"
    }
  ],
  "items": {
    "1": {
      "score": 10,
      "markers": [
        {
          "emplId": "123",
          "name": "张三"
        }
      ]
    }
  }
}
```

Response

> Status: 201 Created

```
{
  "error": 0,
  "result": {
    "id": 1
  }
}
```

#### 修改任务信息

    PUT /api/v2/marks/:id

Input

Name | Type | Description
---- | ---- | ------
title | string | 任务标题
players | array | 被考核人
items | object | 考核项目 itemID: {"score": 5 ...}

```
{
  "title": "新的任务标题",
  "players": [
    {
      "emplId": "456",
      "name": "李四"
    }
  ],
  "items": {}
}
```

Response

> Status: 204 No Content

#### 删除任务

    DELETE /api/v2/marks/:id

Response

> Status: 204 No Content

#### 查看单一任务详情

    GET /api/v2/mark/:id

Response

```
{
  "error": 0,
  "result": {
    "title": "任务标题",
    "players": [],
    "items": {},
    "createTime": '1481079185'
  }
}
```

#### 查看已有任务列表

    GET /api/v2/marks

Response

```
{
  "error": 0,
  "result": [
    {
      "id": "10",
      "title": "任务标题",
      "createTime": '1481079185'
    }
  ]
}
```

### 结果相关
用于数据查询.

#### 查看评分信息

    GET /api/v2/marks/:id/user

Response

```
{
	"error": 0,
	"result": {
		"title": "标题",
		"players": [{
			"name": "张三",
			"avatar": "",
			"emplId": "333"
		}],
		"items": [{
			"id": 6,
			"name": "测试项目",
			"desc": "项目描述",
			"grading": "请如实进行评分",
			"score": "90"
		}],
		"createTime": "1481395046"
	}
}
```

#### 进行评分

	POST /api/v2/results/:id

Auth

要求有评分权限.

Input

Name | Type | Description
---- | ---- | ------
player | string | 被评分人 ID
items | object | 所有项目评分
id | string | 项目 ID, 如以下示例中的 `"5"`
score | number | 项目得分
total | number | 项目总分
```
{
  "player": "897878678",
  "items": [
    {"id":"6","score":72,"total":90}
  ]
}
```

Response

> Status: 204 No Content

#### 查看所有结果

	GET /api/v2/results

Input

Name | Description
---- | ------
begindate | 开始日期
enddate | 结束日期

	?begindate=20160101&enddate=20160201

Response

#### 查看某一任务的结果

	GET /api/v2/results/:markId

Response
