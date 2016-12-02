## v1

### 项目相关
mark-items

#### 新建项目
    POST /api/v1/mark-items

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

    PUT /api/v1/mark-items/:id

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
    DELETE /api/v1/mark-items/:id

Auth

有删除项目的权限.

Response

> Status: 204 No Content

#### 查询已有项目
    GET /api/v1/mark-items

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

    POST /api/v1/marks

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

#### 修改任务

    PATCH /api/v1/marks/:id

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
  ]
}
```

Response

> Status: 204 No Content

#### 删除任务

    DELETE /api/v1/marks/:id

Response

> Status: 204 No Content

#### 查看已有任务

	GET /api/v1/marks

Response

```
{
  "error": 0,
  "result": [
    {
      "id": "10",
      "title": "任务标题",
      "players": [
        {
          "emplId": 456,
          "name": "李四"
        }
      ],
      "items": {
        "1": {
          "score": 10,
          "markers": [
            {
              "emplId": 123,
              "name": "张三"
            }
          ]
        }
      }
    }
  ]
}
```

### 结果相关
用于数据查询.

#### 进行评分

	POST /api/v1/results/:id

Auth

要求有评分权限.

Input

Name | Type | Description
---- | ---- | ------
player | object | 被评分人
score | object | 所有项目评分
:itemId | key | 项目 ID, 如以下示例中的 `"5"`
total | number | 项目总分
points | number | 项目得分
```
{
  "player": {
    "emplId": 456,
    "name": "李四"
  },
  "score": {
    "5": {
      "total": 10,
      "points": 9
    }
  }
}
```

Response

> Status: 204 No Content

#### 查看所有结果

	GET /api/v1/results

Input

Name | Description
---- | ------
begindate | 开始日期
enddate | 结束日期

	?begindate=20160101&enddate=20160201

Response



#### 查看某一任务的结果

	GET /api/v1/results/:markId

Response



app.use(_.get('/api/v1/mark-info/:markId', api.v1.markInfo)); // 不验证权限
app.use(_.post('/api/v1/mark/:markId', api.v1.markIt))
app.use(_.get('/api/v1/results/:markId/mine', api.v1.myMarkResults))
app.use(_.get('/api/v1/results/:markId', api.v1.markResults))