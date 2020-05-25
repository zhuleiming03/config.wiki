# Elasticsearch 安装和配置  
## Head 
> Head 配置
在 config/elasticsearch.yml 中添加配置解决跨域问题
```
 http.cors.enabled: true  
 http.cors.allow-origin: "*"  
```
> Head 启动
```
 npm run start
```
&nbsp;
## ik 分词器
> ik 配置
```
 解压后放到 elasticsearch/plugins/ik 中
```
> 字典配置
```
 1、config 中新增字典文件 xxx.dic
 2、config/IKAnalyzer.cfg.xml 节点 <properties> 中新增 <entry key="ext_dict">xxx.dic</entry>
```
&nbsp;
## kibana
> 中文汉化
```
 config/kibana.yml 中新增 i18n.locale: "zh-CN"
```