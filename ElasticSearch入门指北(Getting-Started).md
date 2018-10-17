Elasticsearch是一个高可伸缩，开源的全文搜索以及数据分析引擎。它可以对大量数据进行近乎实时的存储，查询以及分析。通常情况下，它可以被当作一个基础引擎来为其他应用提供复杂的查询功能。

Elasticsearch可以被用在以下场景:
* 比如当一个在线网站需要为用户提供产品查询时，你可以使用Elasticsearch来存储整个产品目录以及内容，从而为用户提供自动填充提示的功能。
* 比如当收集了日志或者流水数据以后，你可以对数据进行分析，挖掘，更容易找出其中的未来趋势，进行数据统计、总结或者找出异常。同时，推荐使用Logstash（ELK中的L）来收集，聚合或者分析数据，再写入Elasticsearch。一旦数据被写入Elasticsearch，你可以随时查询或者聚合挖掘任何你感兴趣的信息。
* 比如当为某些价格敏感客户提供一个价格提示系统（当客户想要在供应商产品价格下调到X元以下时，为他们提供价格提示），你可以抓取供应商产品价格并提交给Elasticsearch并使用其过滤能力来跟踪价格走势，当价格到达客户的要求时，便可以将价格提示给客户。
* 比如当有一些分析或者商务智能(BI)需求需要能够快速查询、分析、图形化大量数据（百万千万级）时，你可以使用Elasticsearch来存储数据，然后使用Kibana（ELK中的K）将你需要的重要数据组合成一个自定义的可视化仪表盘。另外，你还可以使用Elasticsearch的聚合功能来为你提供复杂的商务智能查询。

后面的文章将会帮助你逐步了解如何设置、运行Elasticsearch，并逐渐分析Elasticsearch的内部运行，教您运行基本的操作（比如索引操作，查询，修改数据等）。在读完本教程以后，你将会对Elasticsearch是什么，以及它是怎么运行的有一个非常好的了解，同时也非常希望您可以从中受到启发而构建出复杂的查询应用并且从您自己的数据中挖掘出更多信息

<a align="right" href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5(Basic-Concept)">基本概念 >></a>

<div align="right">
[基本概念 >>](https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5(Basic-Concept))
</div>