我们从一个最基本的集群状态检查开始着手，从中我们可以看到我们的集群是如何工作的。我们会使用curl去操作，当然你可以使用任何可以实现HTTP协议的工具来操作。假设我们当前已经运行了先前的Elasticsearch节点，我们打开另外一个控制台界面。
我们使用_cat指令来检查集群状态，如果你前面安装了插件Kibana,在Kibana控制台中，点击Dev Tools，将以下脚本填写入数据框中
> GET /_cat/health?v

如果使用curl，可以使用一下脚本复制到终端中  
> curl -X GET "localhost:9200/_cat/health?v"

于是，你可以看到回复：
| epoch | timestamp | cluster | status | node.total | node.data | shards | pri | relo | init | unassign | pending_tasks | max_task_wait_time | active_shards_percent | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| 1475247709 | 17:01:49 | elasticsearch | green | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | - | 100.00% | 

<table>
<tr>
<td>epoch</td>
<td>timestamp</td>
<td>cluster</td>
<td>status</td>
<td>node.total</td>
<td>node.data</td>
<td>shards</td>
<td>pri</td>
<td>relo</td>
<td>init</td>
<td>unassign</td>
<td>pending_tasks</td>
<td>max_task_wait_time</td>
<td>active_shards_percent</td>
</tr>
<tr>
<td>1475247709</td>
<td>17:01:49</td>
<td>elasticsearch</td>
<td>green</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>-</td>
<td>100.00%</td>
</tr>
</table>
从中你可以看到我们的集群名称"elasticsearch"已经启动并且状态为正常(green)
集群的健康状态只会是正常(green)、警告(yellow)、异常(red)中的一种。
* 正常(green) - 一切正常,整个集群的功能都正常。
* 警告(yellow) - 所有数据都可用，但是有一些副本可能不正常(整个集群的功能依旧是正常的)
* 异常(red) - 有一些数据不可用(整个集群的部分功能正常)
**注意：**当集群的健康状态为异常(red)是，集群依旧可以通过可用的分配对某些查询请求提供正常的服务，但是因为有部分分片缺失，务必尽快修复问题。
再次看一下前面的回复信息，由于我们的索引中没有数据，目前我们可以看到总计1个节点，0个分片。值得注意的是，因为我们使用了默认的集群名称(elasticsearch)，同时Elasticsearch在同一台机器上查询节点时默认使用的是单播的方式，因此有几率会导致一个集群启动多个电脑上的节点。在这个情况下，你可以看到大于1个的节点数。
我们也可以使用以下方式列出集群中的节点信息：  
GET /_cat/nodes?v

返回值为:
<table>
<tr>
<td>ip</td>
<td>heap.percent</td>
<td>ram.percent</td>
<td>cpu</td>
<td>load_1m</td>
<td>load_5m</td>
<td>load_15m</td>
<td>node.role</td>
<td>master</td>
<td>name</td>
</tr>
<tr>
<td>127.0.0.1</td>
<td>10</td>
<td>5</td>
<td>5</td>
<td>4.46</td>
<td></td>
<td></td>
<td>mdi</td>
<td>*</td>
<td>PB2SGZY</td>
</tr>
</table>
从上面，我们可以看到我们的节点名称为PB2SGZY,这个就是我们当前集群中的节点的名称。

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5(Basic-Concept)"><< 探索你的集群</a>|
<a href="">列出索引 >></a>
</div>

