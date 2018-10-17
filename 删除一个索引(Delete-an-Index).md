现在，我们来试试将我们刚才创建的索引删除，然后再列出所有索引试试：  
> DELETE /customer?pretty  
GET /_cat/indices?v  

得到了返回值:  

| health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

从上面可以看到我们成功的把索引删除了，这样我们又回到了集群中没有索引的初始状态。  

在我们继续以前，我们再来仔细看一下我们前面使用的命令:
> PUT /customer  
PUT /customer/_doc/1  
{  
  "name": "John Doe"  
}  
GET /customer/_doc/1  
DELETE /customer  

仔细查看命令以后，我们可以吧命令归纳为以下格式:  
`<HTTP Verb> /<Index>/<Type>/<ID>`

由于几乎所有的Elasticsearch命令都是这种格式，因此记住这个格式将对你以后的操作又非常大的帮助。  

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%9F%A5%E8%AF%A2%E4%B8%80%E4%B8%AA%E6%96%87%E6%A1%A3(Index-and-Query-a-Document)"><< 创建并查询一个文档</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%94%B9%E5%8F%98%E4%BD%A0%E7%9A%84%E6%96%87%E6%A1%A3%E6%95%B0%E6%8D%AE(Modifying-Your-Data)">修改你的文档数据 >></a>
</div>

