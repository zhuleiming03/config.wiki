## 分词器操作
> 最少切分
```
GET _analyze
{
  "analyzer": "ik_smart",
  "text": "驱蚊花露水"
}
```
> 最细粒度划分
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
PUT test
{
  "mappings": {
    "properties": {
      "name": {
        "type": "text"
      },
      "author": {
        "type": "text"
      },
      "year": {
        "type": "long"
      },
      "tag": {
        "type": "keyword"
      }
    }
  }
}
```
```
PUT test/_doc/1
{
  "name": "未来天王",
  "author": "陈词滥调",
  "year": 2020,
  "tag": "穿越"
}
```
> GET 查询一个文档
```
GET test/_doc/1
```
```
GET test/_doc/_search?q=author:陈词滥调
```
> POST 修改一个文档部分值
```
POST test/_doc/1/_update
{
  "doc": {
    "name": [
      "回到过去变成猫",
      "未来天王"
    ]
  }
}
```
> DELETE 删除一个文档
```
DELETE test/_doc/1
```
&nbsp; 
## 高级查询
> match 字段匹配查询
```
GET test/_doc/_search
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
GET test/_doc/_search
{
  "_source": "name"
}
```
> sort 排序
```
GET test/_doc/_search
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
GET test/_doc/_search
{
  "from": 1,
  "size": 2
}
```
> bool 多条件判断查询 bool(where)  must(and)  should(or)  must_not(not) filter(between) 
```
GET test/_doc/_search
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
GET test/_doc/_search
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
            "year": "2010"
          }
        }
      ]
    }
  }
}
```
```
GET test/_doc/_search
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
GET test/_doc/_search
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
              "gt": 2002,
              "lt": 2019
            }
          }
        }
      ]
    }
  }
}
```
&nbsp; 
## 模糊查询和精确查询
> keyword 是不能被分词器分割，必须完全匹配，否则查不到
```
GET test/_doc/_search
{
  "query": {
    "match": {
      "tag": "玄幻"
    }
  }
}
```
> text 可以被分割，可模糊查询，多个条件用空格分开，只要满足其中一个条件就可以查出，按权重排序
```
GET test/_doc/_search
{
  "query": {
    "match": {
      "name": "到 来"
    }
  }
}
```
> term 精确查询，只能根据最小分词单元匹配（text中的单字节或者keyword）
```
GET test/_doc/_search
{
  "query": {
    "term": {
      "name": "猫"
    }
  }
}
```
&nbsp; 
## 高亮查询
> highlight 返回结果自动给关键字添加<html>标签
```
GET test/_doc/_search
{
  "query": {
    "match": {
      "author": "词滥"
    }
  },
  "highlight": {
    "fields": {
      "author": {}
    }
  }
}
```
```
GET test/_doc/_search
{
  "query": {
    "match": {
      "author": "词滥"
    }
  },
  "highlight": {
    "pre_tags": "<a>",
    "post_tags": "</a>",
    "fields": {
      "author": {}
    }
  }
}
```