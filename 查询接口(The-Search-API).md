现在，我们来尝试一些简单的查询。查询有两个基本的方法：一个是将查询参数放到URI中一起推送，或者将查询参数放入请求体(request body)中。请求体方式更好，因为可以将查询参数格式化为易读的JSON格式。我们会尝试一个URI方式，但是余下的所有方式，我们都只会使用请求体方式。  

查询都需要使用_search命令，下面的例子会返回所有bank索引中的文档:
> GET /bank/_search?q=*&sort=account_number:asc&pretty  

让我们先来解析一下这个命令。首先我们对bank索引执行查询操作(_search)，其中参数`q=*`代表了Elasticsearch需要找出索引中所有的文档,参数`sort=account_number:asc`标识对于结果集根据`account_number`进行升序排列，参数`pretty`告诉Elasticsearch返回JSON数据时使用易读的JSON格式。  

返回值如下(部分数据):  
> {  
  "took" : 63,  
  "timed_out" : false,  
  "_shards" : {  
    "total" : 5,  
    "successful" : 5,  
    "skipped" : 0,  
    "failed" : 0  
  },  
  "hits" : {  
    "total" : 1000,  
    "max_score" : null,  
    "hits" : [ {  
      "_index" : "bank",  
      "_type" : "_doc",  
      "_id" : "0",  
      "sort": [0],  
      "_score" : null,  
      "_source" :
 {"account_number":0,"balance":16623,"firstname":"Bradshaw","lastname":"Mckenzie","age":29,"gender":"F","address":"244 Columbus Place","employer":"Euron","email":"bradshawmckenzie@euron.com","city":"Hobucken","state":"CO"}  
    }, {  
      "_index" : "bank",  
      "_type" : "_doc",  
      "_id" : "1",  
      "sort": [1],  
      "_score" : null,  
      "_source" : {"account_number":1,"balance":39225,"firstname":"Amber","lastname":"Duke","age":32,"gender":"M","address":"880 Holmes Lane","employer":"Pyrami","email":"amberduke@pyrami.com","city":"Brogan","state":"IL"}  
    }, ...  
    ]  
  }  
}  

从返回值中，我们可以看到以下内容:  
* `took`-Elasticsearch执行这个查询使用的时间(ms)  
* `timed_out`-告诉我们查询是否超时  
* `_shards`-告诉我们查询了多少分片，以及其中有多少个成功，多少个失败  
* `hits`-查询结果  
* `hits.total`-满足查询条件的文档总数量  
* `hits.hits`-实际结果数组（默认返回前10个文档）  
* `hits.sort`-排序的键值(如果根据score排序，则不会显示)  
* `hits._score,hits.max_score`-暂时忽略  

下面是使用请求体的查询方式，查询的功能和前面的一样:
> GET /bank/_search  
{  
  "query": { "match_all": {} },  
  "sort": [  
    { "account_number": "asc" }  
  ]  
}  

上面例子中可以看出，与URI方式区别在于我们使用一个JSON查询代替了`q=*`参数，具体的JSON查询我们会在下一章节讨论。  

注意一下，当你获取到你查询的结果以后，Elasticsearch在服务器端对于当前的操作也就全部完成了，不会保留任何游标或者记录。这一点和SQL查询需要反复读取下一个记录的方式完全不同。  


<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%8E%A2%E7%B4%A2%E4%BD%A0%E7%9A%84%E6%95%B0%E6%8D%AE(Exploring-Your-Data)"><< 探索你的数据</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%9F%A5%E8%AF%A2%E8%AF%AD%E5%8F%A5%E7%AE%80%E4%BB%8B(Introducing-the-Query-Language)">查询语句简介 >></a>
</div>






