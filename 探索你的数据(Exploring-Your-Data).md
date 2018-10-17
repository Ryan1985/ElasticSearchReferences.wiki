### 样本数据集(Sample Dataset)  
通过前面的章节，我们已经对基础概念有了简单的认识，现在来尝试一下更为现实的数据样本集合。我们已经准备了一份虚拟的客户银行账户的信息，每一个文档的结构都是统一的，如下：  
> {  
    "account_number": 0,  
    "balance": 16623,  
    "firstname": "Bradshaw",  
    "lastname": "Mckenzie",  
    "age": 29,  
    "gender": "F",  
    "address": "244 Columbus Place",  
    "employer": "Euron",  
    "email": "bradshawmckenzie@euron.com",  
    "city": "Hobucken",  
    "state": "CO"  
}  

如果你对数据来源感兴趣，可以告诉你数据来源为从[www.json-generator.com](http://www.json-generator.com/)生成，所以请忽略里面的实际值以及数据，因为都是随机产生的。  

### 加载样本数据集(Loading the Sample Dataset)  
你可以从[这里](https://github.com/elastic/elasticsearch/blob/master/docs/src/test/resources/accounts.json?raw=true)下载样本数据集。解压然后让集群加载这些数据：  
> curl -H "Content-Type: application/json" -XPOST "localhost:9200/bank/_doc/_bulk?pretty&refresh" --data-binary "@accounts.json"  
curl "localhost:9200/_cat/indices?v"  

返回值为:

| health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| yellow | open | bank | l7sSYV2cQXmu6_4rJWVIww | 5 | 1 | 1000 | 0 | 128.6kb | 128.6kb |


可以看出，我们成功的将1000个文档写入了bank索引(type为默认的_type)  


<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%B9%E9%87%8F%E5%A4%84%E7%90%86(Batch-Processing)"><< 批量处理</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3(The-Search-API)">查询接口 >></a>
</div>
