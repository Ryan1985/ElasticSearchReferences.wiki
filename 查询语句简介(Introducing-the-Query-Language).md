Elasticsearch使用了特定的JSON格式语言来进行查询，这个语言被称为Query DSL。这种查询语言非常简介并且可以一眼看出大概意义，但是最好的学习方式还是试着写几个基础的查询。  

让我们回到最后那个例子，我们使用了一下的查询：  
> GET /bank/_search  
{  
  "query": { "match_all": {} }  
}  

让我们来解析一下上面的语法，`query`部分告诉了我们这里会存放查询的定义，`match_all`部分是我们放置需要查询的条件的地方。`match_all`查询就是查询所有文档的意思。

除了`query`参数，我们还能通过其他参数来影响返回结果。我们前面有使用过`sort`的例子，下面我们试着使用`size`：  
> GET /bank/_search  
{  
  "query": { "match_all": {} },  
  "size": 1  
}  

注意，如果size不被指定，那么它的默认值为10。  

下面的例子表示我们查询了所有的文档并只返回第10到19个文档：  
> GET /bank/_search  
{  
  "query": { "match_all": {} },  
  "from": 10,  
  "size": 10  
}  

`from`参数(起始为0)指定了返回的文档需要从结果集中的第几个开始，`size`指定了返回的结果集应该包含多少个文档。这个特性对于分页非常有帮助。注意，如果不指定`from`，那么默认为0。  

下面的例子则使用了`match_all`查询，并且根据`balance`字段进行倒序排序，并且只返回最前面的10个文档(`from`=0，`size`=10)： 
> GET /bank/_search  
{  
  "query": { "match_all": {} },  
  "sort": { "balance": { "order": "desc" } }  
}  

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(The-Search-API)"><< 查询接口</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%A7%E8%A1%8C%E6%9F%A5%E8%AF%A2%E6%93%8D%E4%BD%9C(Executing-Searches)">执行查询操作 >></a>
</div>
