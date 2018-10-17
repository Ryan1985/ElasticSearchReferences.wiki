除了创建、修改和删除单个文档，Elasticsearch提供了合并所有以上操作的批量处理接口(_bulk API)。这是一个对于多操作处理的执行效率以及减少带宽消耗非常重要的手段。  

我们可以使用以下命令批量将两个文档(ID:1 - John Doe, ID:2 - Jane Doe)一起写入：  
> POST /customer/_doc/_bulk?pretty  
{"index":{"_id":"1"}}  
{"name": "John Doe" }  
{"index":{"_id":"2"}}  
{"name": "Jane Doe" }  

下面的例子展示了使用批量命令来修改第一个文档(ID=1)并且删除第二个文档(ID=2)的操作：  
> POST /customer/_doc/_bulk?pretty  
{"update":{"_id":"1"}}  
{"doc": { "name": "John Doe becomes Jane Doe" } }  
{"delete":{"_id":"2"}}  

注意上面的删除操作，因为删除只需要ID即可，因此不需要提供文件内容。  

批量操作不会因为中间某个命令出错而停止，如果有一个操作失败了，它将继续执行剩下的操作。当批量命令返回时，会提供每一个操作的执行结果(顺序和提交时候相同)，你可以根据返回值来验证操作是否成功执行。

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%A0%E9%99%A4%E6%96%87%E6%A1%A3(Deleting-Documents)"><< 删除文档</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%8E%A2%E7%B4%A2%E4%BD%A0%E7%9A%84%E6%95%B0%E6%8D%AE(Exploring-Your-Data)">探索你的数据 >></a>
</div>
