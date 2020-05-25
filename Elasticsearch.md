# Elasticsearch 安装和配置  
## Head 安装和配置  
### Head 配置
在 config/elasticsearch.yml 中添加配置解决跨域问题
> http.cors.enabled: true  
> http.cors.allow-origin: "*"  
### Head 启动
> npm run start

# Elasticsearch 操作 
## 分词器命令
```123
GET _analyze
{"analyzer":"ik_smart","text":"驱蚊花露水"}

GET _analyze
{"analyzer":"ik_max_word","text":"驱蚊花露水"}
```
## 简单操作 


