现在，我们已经看到了不少基本的查询参数，让我们再更进一步看一下DSL查询语句。我们先来看看返回的文档字段。一般情况下，所有的查询都会返回一个完整的JSON文档，它的返回都是整个source(查询结果里的_source字段)。如果我们不希望返回整个文档，ES允许我们只返回文档中的某些字段。  
下面的例子展示了返回`account_number`和`balance`两个字段：  
> GET /bank/_search  
{  
  "query": { "match_all": {} },  
  "_source": ["account_number", "balance"]  
}  

注意一点，上面的查询依旧会返回_source字段，但是_source字段中只有`account_number`和`balance`两个字段。  
如果你有一点SQL背景，上面的示例有一点像SQL里的`SELECT FROM`的查询列部分。  

在让我们看一看QUERY的部分。在前面几个例子中，我们已经使用过`match_all`方式来查询所有文档。现在我们来看看另一种查询关键字`match`，这个也可以认为是查询部分文档的一种基本的查询关键字。  

下面的例子返回了`account_number`为20的文档：  
> GET /bank/_search  
{  
  "query": { "match": { "account_number": 20 } }  
}  

下面这个例子返回了所有`address`字段中带`mill`的文档：  
> GET /bank/_search  
{  
  "query": { "match": { "address": "mill" } }  
}  

下面这个例子返回了所有`address`带`mill`或者`lane`的文档：  
> GET /bank/_search  
{  
  "query": { "match": { "address": "mill lane" } }  
}  

下面这个例子是一个`match`的变种(`match_phrase`)，返回了所有`address`字段中带有`mill lane`的文档：  
> GET /bank/_search  
{  
  "query": { "match_phrase": { "address": "mill lane" } }  
}  

接着我们来看一下`bool`关键字查询。`bool`关键字允许我们将多个小查询逻辑合并为一个大的逻辑。  
下面的例子是组合了两个`match`关键字，成为查询`address`字段中带有`mill`以及`lane`的文档：  
> GET /bank/_search  
{  
  "query": {  
    "bool": {  
      "must": [  
        { "match": { "address": "mill" } },  
        { "match": { "address": "lane" } }  
      ]  
    }  
  }  
}  

上面的例子使用了`bool`和`must`关键字来表明只有当所有条件都满足时，文档才会被匹配到。  
相反，下面的例子中我们同样组合了两个`match`关键字，但是查询的是`address`字段中带有`mill`或者`lane`的文档：  
> GET /bank/_search  
{  
  "query": {  
    "bool": {  
      "should": [  
        { "match": { "address": "mill" } },  
        { "match": { "address": "lane" } }  
      ]  
    }  
  }  
}  

上面的例子使用了`bool`和`should`关键字来表示至少有一个条件满足时，文档将会被匹配到。  
下面的例子我们组合了两个`match`关键字，查询的是`address`中即没有`mill`也没有`lane`的文档：  
GET /bank/_search  
{  
  "query": {  
    "bool": {  
      "must_not": [  
        { "match": { "address": "mill" } },  
        { "match": { "address": "lane" } }  
      ]  
    }  
  }  
}  

上面的例子使用了`bool`和`must_not`关键字来表示所有条件均不满足时，文档将会被匹配到。  

我们还可以在一个`bool`查询中同时包含`must`,`should`,或者`must_not`，而且，我们可以在`bool`查询中嵌套`bool`以形成一个多层的复杂逻辑结构。  
下面的例子返回了`age`=40但是`state`!=ID的文档：  
> GET /bank/_search  
{  
  "query": {  
    "bool": {  
      "must": [  
        { "match": { "age": "40" } }  
      ],  
      "must_not": [  
        { "match": { "state": "ID" } }  
      ]  
    }  
  }  
}  


<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%9F%A5%E8%AF%A2%E8%AF%AD%E5%8F%A5%E7%AE%80%E4%BB%8B(Introducing-the-Query-Language)"><< 查询语句简介</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%A7%E8%A1%8C%E6%9F%A5%E8%AF%A2%E6%93%8D%E4%BD%9C(Executing-Searches)">执行过滤器 >></a>
</div>


