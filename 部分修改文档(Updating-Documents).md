除了新增和替换文档，我们还可以部分修改文档。但是请注意，Elasticsearch在实际上并不是直接替换或者修改文档，当我们更新一个文档时，Elasticsearch会删除老的文档，然后重新添加一个新的文档并索引它。

下面的例子展示了我们如何对前面ID为1的文档进行部分更新，将name字段的值调整为"Jane Doe":  
> POST /customer/_doc/1/_update?pretty  
{  
  "doc": { "name": "Jane Doe" }  
}  

下面的例子展示了我们如何对前面ID为1的文档进行部分更新，将name字段的值调整为"Jane Doe"，同时添加一个新的age字段：  
> POST /customer/_doc/1/_update?pretty  
{  
  "doc": { "name": "Jane Doe", "age": 20 }  
}  

部分更新还可以使用简单的脚本来实现更新，下面的例子展示了将age字段的值增加5：  
> POST /customer/_doc/1/_update?pretty  
{  
  "script" : "ctx._source.age += 5"  
}  

在上面的例子中，ctx._source代表的是当前文档的_source字段(即实际文档值)。  
Elasticsearch提供了通过一个查询条件批量更新文档的功能，类似于SQL里的UPDATE...WHERE语句功能

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%94%B9%E5%8F%98%E4%BD%A0%E7%9A%84%E6%96%87%E6%A1%A3%E6%95%B0%E6%8D%AE(Modifying-Your-Data)"><< 改变你的文档数据</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%A0%E9%99%A4%E6%96%87%E6%A1%A3(Deleting-Documents)">删除文档 >></a>
</div>

