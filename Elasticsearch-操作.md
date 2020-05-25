## 分词器操作
> 简单分词
```
GET _analyze
{
  "analyzer": "ik_smart",
  "text": "驱蚊花露水"
}
```
> 最大分词
```
GET _analyze
{
  "analyzer": "ik_max_word",
  "text": "驱蚊花露水"
}
```  
&nbsp; 
## 简单增删改查操作 
> PUT 新增一个索引或文档
```
PUT /test1/article/1
{
  "name": "未来天王",
  "author": "陈词滥调"
}
```
> GET 查询一个文档
```
GET /test1/article/1
```
> POST 修改一个文档部分值
```
POST test1/article/1
{
  "doc": {
    "name": [
      "回到过去编程猫",
      "未来天王"
    ]
  }
}
```
> DELETE 删除一个文档
```
DELETE test1/article/1
```