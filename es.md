### 入门
[1](https://es.xiaoleilu.com/050_Search/20_Query_string.html)
### es 集群健康检查
curl -XGET 127.0.0.1:9200/_cluster/health?pretty

### elasticsearch集群环境重启 [参考 1](https://my.oschina.net/u/2380882/blog/809068) [参考 2](http://www.jianshu.com/p/7b010806c58e) [参考3](http://wdxtub.com/2016/09/28/elasticsearch-cluster-guide/)
###### 1.集群停服：
```
curl -XPUT http://10.184.57.168:9200/_cluster/settings -d'

{

"transient" : {

"cluster.routing.allocation.enable" : "none"

}

}'
```
###### 2. 关闭集群中的某一个节点
###### 3. 启动关闭的节点确保节点加入集群

###### 4.恢复分片分配：
```
curl -XPUT 10.184.57.168:9200/_cluster/settings -d'

{

"transient" : {

"cluster.routing.allocation.enable" : "all"

}

}'
```
###### 5.等待集群健康值恢复到绿色
###### 6. 重复以上操作重启其他节点

### 动态加入节点 [参考1](http://www.voidcn.com/blog/gamer_gyt/article/p-6494325.html) [参考2](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-node.html)

### 集群搭建
[1](http://www.cnblogs.com/yjf512/p/4865930.html)
[2](http://www.jianshu.com/p/a4d236ed17c3)
[33](https://www.elastic.co/guide/cn/elasticsearch/guide/current/administration.html)

### 健康状态
https://enginx.net/2016/11/23/%E5%9C%A8elasticsearch5%E4%B8%AD%E4%BD%BF%E7%94%A8elasticsearch-head%E6%8F%92%E4%BB%B6.html

### 参数
http://siye1982.github.io/2015/09/17/es-optimize/
