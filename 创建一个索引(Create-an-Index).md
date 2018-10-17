现在，我们来试着创建一个名称为"customer"的所有，并且再次列出全部索引：
> PUT /customer?pretty  
GET /_cat/indices?v

第一个命令中，我们使用了PUT谓词创建了一个名称为"customer"的索引，再参数部分添加了pretty,它可以告诉Elasticsearch当返回值为JSON数据时，将数据格式化为更容易阅读的格式。
返回结果为:

| health | status | index | uuid | pri | rep | docs.count | docs.deleted | store.size | pri.store.size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| yellow | open | customer | 95SQ4TSUT7mWBT7VNHH67A | 5 | 1 | 0 | 0 | 260b | 260b |

第二个命令的返回值告诉了我们现在有1个名称为customer的索引，并且他有5个主分片以及1个副本，索引中没有数据(0 document)  

也许你也注意到了customer索引的状态为警告(yellow)，根据我们先前的讲解，这个警告意味着有一些副本目前工作不正常。原因为Elasticsearch默认创建一个副本，由于我们当前集群中只有一个节点，为了高可用性(一个副本和主分片不能在同一个节点)，当前的副本是无法正常工作的，只有当集群中有另外至少一个节点加入以后才会恢复正常。只要有新的节点加入集群，这个索引的状态会自动变为正常(green)。

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%97%E5%87%BA%E7%B4%A2%E5%BC%95(List-All-Indices)"><< 列出索引</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%88%9B%E5%BB%BA%E5%B9%B6%E6%9F%A5%E8%AF%A2%E4%B8%80%E4%B8%AA%E6%96%87%E6%A1%A3(Index-and-Query-a-Document)">创建并查询一个文档 >></a>
</div>