现在我们来试试放些东西到我们的customer索引。我们会放一个ID为1的customer文档到我们的customer索引，就像下面这样：  
> PUT /customer/_doc/1?pretty  
{  
  "name": "John Doe"  
}  

然后获得返回值:  
> {  
  "_index" : "customer",  
  "_type" : "_doc",  
  "_id" : "1",  
  "_version" : 1,  
  "result" : "created",  
  "_shards" : {  
    "total" : 2,  
    "successful" : 1,  
    "failed" : 0  
  },  
  "_seq_no" : 0,  
  "_primary_term" : 1  
}  

从上面的返回值中，我们可以看到一个新的customer文档已经被成功地放入了customer索引。这个文档有一个值为1(由我们创建时指定)的内部id。  
有一点需要注意，Elasticsearch不强制要求在我们创建一个文档前必须先创建一个索引。比如上面的例子，当创建文旦时，如果Elasticsearch发现没有customer索引，他会自动创建这个索引并将文档放入索引中。  

现在来试试获取那个我们放入的文档：  
> GET /customer/_doc/1?pretty  

我们会得到返回值：  
> {  
  "_index" : "customer",  
  "_type" : "_doc",  
  "_id" : "1",  
  "_version" : 1,  
  "found" : true,  
  "_source" : { "name": "John Doe" }  
}  

我们仅得到了一个简单的返回，里面有这个文档的索引（_index），类型(_type)，id(_id),版本(_version)，是否获取到(found)，数据(_source),而数据(_source)的内容就是我们前面保存的数据的JSON格式对象。  

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AA%E7%B4%A2%E5%BC%95(Create-an-Index)"><< 创建一个索引</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%A0%E9%99%A4%E4%B8%80%E4%B8%AA%E7%B4%A2%E5%BC%95(Delete-an-Index)">删除一个索引 >></a>
</div>

