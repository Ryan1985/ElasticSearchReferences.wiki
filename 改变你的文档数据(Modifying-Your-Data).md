Elasticsearch为数据的维护以及查询提供了准实时的性能。默认情况下，在你提交增删改查操作到可以查询到实际数据影响的时间为1秒（数据刷新间隔时间）。这一点上和很多其他固化显示的数据平台实时(比如sql)有很大区别。  

### 创建和替换文档(Indexing/Replacing Documents)
我们前面已经介绍过如何创建一个文档，再来回忆一下命令：  
> PUT /customer/_doc/1?pretty  
{  
  "name": "John Doe"  
}  

同样，上面的命令会将这个文档保存入customer索引，文档的ID为1.如果我们再次执行下面这个命令，Elasticsearch将会使用新的文档覆盖(重新索引)原来的文档：  
> PUT /customer/_doc/1?pretty  
{  
  "name": "Jane Doe"  
}  

上面的命令修改了ID为1的文档中的name字段，从"John Doe"修改为"Jane Doe"。从另外一方面说，如果我们使用不同的ID，Elasticsearch将会创建一个新的文档，而已经存在的文档将不会被改变,比如下面这个命令:  
> PUT /customer/_doc/2?pretty  
{  
  "name": "Jane Doe"  
}  

上面的命令将会创建一个新的ID为2的文档。  

当创建文档时，可以不指定ID，这个情况下，Elasticsearch会自动创建一个随机的ID作为文档的ID保存。实际生成的ID(或者我们自己指定的ID)会作为返回值的一部分返回到请求方。  

下面的命令展示了如何不指定ID创建文档：
> POST /customer/_doc?pretty  
{  
  "name": "Jane Doe"  
}  

**注意**
上面的例子中，我们使用了POST，而不是PUT，如果希望不指定ID而创建文档，则需要使用POST，而不是PUT。  


<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%A0%E9%99%A4%E4%B8%80%E4%B8%AA%E7%B4%A2%E5%BC%95(Delete-an-Index)"><< 删除一个索引</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E9%83%A8%E5%88%86%E4%BF%AE%E6%94%B9%E6%96%87%E6%A1%A3(Updating-Documents)">部分更新文档 >></a>
</div>

