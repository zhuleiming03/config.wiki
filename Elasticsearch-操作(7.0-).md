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
## 基本增删改查操作 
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
GET test1/article/1
GET test1/article/_search?q=author:陈词滥调
```
> POST 修改一个文档部分值
```
POST test1/article/1/_update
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
&nbsp; 
## 高级查询
> match 字段匹配查询
```
GET test1/article/_search
{
  "query": {
    "match": {
      "author": "陈词"
    }
  }
}
```
> _source 返回指定字段结果
```
GET test1/article/_search
{
  "_source": "name"
}
```
> sort 排序
```
GET test1/article/_search
{
  "sort": [
    {
      "year": {
        "order": "desc"
      }
    }
  ]
}
```
> from 分页 from（启始值）size（大小）
```
GET test1/article/_search
{
  "from": 1,
  "size": 2
}
```
> bool 多条件判断查询 bool(where)  must(and)  should(or)  must_not(not) filter(between) 
```
GET test1/article/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "author": "陈词"
          }
        },
        {
          "match": {
            "year": "2007"
          }
        }
      ]
    }
  }
}
``` 
```
GET test1/article/_search
{
  "query": {
    "bool": {
      "should": [
        {
          "match": {
            "author": "陈词"
          }
        },
        {
          "match": {
            "year": "2018"
          }
        }
      ]
    }
  }
}
```
```
GET test1/article/_search
{
  "query": {
    "bool": {
      "must_not": [
        {
          "match": {
            "author": "陈词"
          }
        }
      ]
    }
  }
}
```
```
GET test1/article/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "author": "陈词"
          }
        }
      ],
      "filter": [
        {
          "range": {
            "year": {
              "gt": 2008,
              "lt": 2019
            }
          }
        }
      ]
    }
  }
}
```
> 模糊查询（match） 多个条件用空格分开 只要满足其中一个条件就可以查出 按权重排序
```
GET test1/article/_search
{
  "query": {
    "match": {
      "name": "到 来"
    }
  }
}
```
> 精确查询（term）根据倒排索引精确查询，match 则使用分词器解析文档后查询
