聚合是一种将数据分组并且抽取分析的能力。如果用最简单的方式去理解，可以将它类比为SQL语句中的GROUP BY以及各种SQL的聚合函数。在Elasticsearch中，你可以在一个返回响应中获取到符合条件的数据以及聚合的结果。这个能力可以有效提高查询的效率以及避免多次网络通讯引起的网络负载。  
下面的例子展示了将账户信息根据`state`字段分组然后返回前十条数据的脚本：  
> GET /bank/_search  
{  
  "size": 0,  
  "aggs": {  
    "group_by_state": {  
      "terms": {  
        "field": "state.keyword"  
      }  
    }  
  }  
}  

在SQL理，上面的脚本的逻辑类似于：  
>SELECT state, COUNT(*) FROM bank GROUP BY state ORDER BY COUNT(*) DESC LIMIT 10;  

返回值如下(摘取了部分):  
> {  
  "took": 29,  
  "timed_out": false,  
  "_shards": {  
    "total": 5,  
    "successful": 5,  
    "skipped" : 0,  
    "failed": 0  
  },  
  "hits" : {  
    "total" : 1000,  
    "max_score" : 0.0,  
    "hits" : [ ]  
  },  
  "aggregations" : {  
    "group_by_state" : {  
      "doc_count_error_upper_bound": 20,  
      "sum_other_doc_count": 770,  
      "buckets" : [ {  
        "key" : "ID",  
        "doc_count" : 27  
      }, {  
        "key" : "TX",  
        "doc_count" : 27  
      }, {  
        "key" : "AL",  
        "doc_count" : 25   
      }, {  
        "key" : "MD",  
        "doc_count" : 25  
      }, {  
        "key" : "TN",  
        "doc_count" : 23  
      }, {  
        "key" : "MA",  
        "doc_count" : 21  
      }, {  
        "key" : "NC",  
        "doc_count" : 21  
      }, {  
        "key" : "ND",  
        "doc_count" : 21  
      }, {  
        "key" : "ME",  
        "doc_count" : 20  
      }, {  
        "key" : "MO",  
        "doc_count" : 20  
      } ]  
    }  
  }  
}  

我们可以看到，有27个`ID`文档，27个`TX`文档，25个`AL`文档，等等。  
注意我们设置了`size=0`，因此返回结果中将不会显示查询记录而是只有聚合结果。  
基于前面的聚合，下面我们来计算一下根据`state`统计的平均值(同样，我们只取前10个文档进行计算)：  
>GET /bank/_search  
{  
  "size": 0,  
  "aggs": {  
    "group_by_state": {  
      "terms": {  
        "field": "state.keyword"  
      },  
      "aggs": {  
        "average_balance": {  
          "avg": {  
            "field": "balance"  
          }  
        }  
      }  
    }  
  }  
}  
注意我们如何将`average_balance`聚合嵌入到`group_by_state`聚合中的。这个是一个通用的格式。你可以在聚合请求中嵌套另一个聚合请求来抽象你的统计结果。  
基于上面的聚合，我们来看一下如何根据`average_balance`来排序：  
>GET /bank/_search  
{  
  "size": 0,  
  "aggs": {  
    "group_by_state": {  
      "terms": {  
        "field": "state.keyword",  
        "order": {  
          "average_balance": "desc"  
        }  
      },  
      "aggs": {  
        "average_balance": {  
          "avg": {  
            "field": "balance"  
          }  
        }  
      }  
    }  
  }  
}  

下面这个例子展示了我们根据年龄段分组(20-29,30-39,40-49)，然后对每一个年龄段的文档根据性别以及`average_balance`来进行聚合:  
>GET /bank/_search  
{  
  "size": 0,  
  "aggs": {  
    "group_by_age": {  
      "range": {  
        "field": "age",    
        "ranges": [  
          {  
            "from": 20,  
            "to": 30  
          },  
          {  
            "from": 30,  
            "to": 40  
          },  
          {  
            "from": 40,  
            "to": 50  
          }  
        ]  
      },  
      "aggs": {  
        "group_by_gender": {  
          "terms": {  
            "field": "gender.keyword"  
          },  
          "aggs": {  
            "average_balance": {  
              "avg": {  
                "field": "balance"  
              }  
            }  
          }  
        }  
      }  
    }  
  }  
}  

其实还有很多其他的聚合方法，我们在这里不再详细展开。如果你希望得到更完整的聚合内容，可以查看聚合指南(aggregations reference guide )。  



<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%A7%E8%A1%8C%E6%9F%A5%E8%AF%A2%E6%93%8D%E4%BD%9C(Executing-Searches)"><< 执行过滤器</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%A7%E8%A1%8C%E8%81%9A%E5%90%88(Executing-Aggregations)">小结 >></a>
</div>
