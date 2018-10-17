删除一个文档是非常直接简单的，下面的例子展示了如何删除我们前面添加的ID为2的文档：  
> DELETE /customer/_doc/2?pretty  

同样，你可以通过根据查询删除功能来实现删除指定的文档。值得注意的是，删除整个索引的效率要比删除索引中所有文件的效率高的多。

<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E9%83%A8%E5%88%86%E4%BF%AE%E6%94%B9%E6%96%87%E6%A1%A3(Updating-Documents)"><< 部分更新文档</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%89%B9%E9%87%8F%E5%A4%84%E7%90%86(Batch-Processing)">批量处理 >></a>
</div>