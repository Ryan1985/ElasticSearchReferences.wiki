在上一节中，我们故意忽略了评分这个细节(返回结果中的`_score`字段)。评分(score)是一个数字，用来衡量筛选出来的文档与我们的查询条件的符合程度。评分越高，说明这个文档越符合我们的查询条件，反之则说明越不符合。  
但是我们的查询并不总是需要产生评分，通常情况下，我们只是将文档从集合中筛选出来。Elasticsearch了解到了这一类场景，并且可以有选择的去除不必要的评分计算。  
我们前面介绍到的`bool`查询同样也支持`filter`语句来限制查询的评分计算。下面我们来举一个例子，例子中使用了`range`查询方式将文档中的一个字段从某一个范围中过滤出来，一般情况下，`range`都是对数字或者时间进行过滤。  
下面的例子使用了`bool`查询将过滤出`balance`在20000到30000范围内的
文档。换句话说，我们希望找到所有`balance`在20000到30000之间的文档：  
> GET /bank/_search  
{  
  "query": {  
    "bool": {  
      "must": { "match_all": {} },  
      "filter": {  
        "range": {  
          "balance": {  
            "gte": 20000,  
            "lte": 30000  
          }  
        }  
      }  
    }  
  }  
}  

仔细看一下上面的例子，`bool`查询包括了一个`match_all`的条件（位于query中）以及一个`range`查询(位于filter中)。我们可以使用其他任何查询条件来替换query和filter部分。在上面的例子中，我们很明确可以看出是查询所有在`range`范围中的文档，文档之间没有优先级。  
除了`match_all`,`match`,`bool`以及`range`查询，还有许多其他的查询类型，这里我们就不展开了，因为我们已经对查询是如何工作的有了基本的理解，其他的查询方式在我们后面的学习以及试验过程中将不会太困难。  


<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%9F%A5%E8%AF%A2%E8%AF%AD%E5%8F%A5%E7%AE%80%E4%BB%8B(Introducing-the-Query-Language)"><< 执行查询操作</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%A7%E8%A1%8C%E8%BF%87%E6%BB%A4%E5%99%A8(Excuting-Filters)">执行聚合 >></a>
</div>

