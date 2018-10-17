> 如果你使用[Elastic Cloud](https://www.elastic.co/cloud)中的Elasticsearch Service，你可以跳过整个安装过程。

Elasticsearch的运行需要Java8以上版本。目前至写这个文档时，推荐使用Oracle JDK版本1.8.0_131。由于JAVA的安装方法因不同的平台而不同，因此此处我们不再赘述。Oracle的官方推荐安装文档可以在[Oracle官方网站](http://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)中查看。另外，在安装Elasticsearch以前，请务必检查环境中的Java版本，方法为:
> java -version<br/> 
echo $JAVA_HOME

当Java环境都已设置完毕以后，我们便可以下载并且运行Elasicsearch。最新的安装包可以在[这里](https://www.elastic.co/downloads/elasticsearch)找到，历史的安装包可以在[这里](https://www.elastic.co/downloads/past-releases)找到。每一个安装包你都可以选择zip,tar,deb或者RPM方式，如果是windows环境，可以下载msi安装包.
## 使用tar方式安装示例
tar文件可以使用以下指令下载(Elasticsearch6.4.2为例)：
> curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.4.2.tar.gz

然后解压缩:
> tar -xvf elasticsearch-6.4.2.tar.gz

在当前文件加下会生成许多文件和目录，然后我们进入bin目录：
> cd elasticsearch-6.4.2/bin

最后，我们启动节点（单集群）:
> ./elasticsearch

## 使用MSI Windows安装包
对于windows用户，我们推荐使用MSI的方式安装，安装包里包含一个GUI用户界面，界面会引导你完成安装步骤。
首先，下载Elasticsearch（6.4.2为例）:[点此下载](https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.4.2.msi)
然后双击下载的文件，启动GUI界面
![](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/msi_installer/msi_installer_locations.png)  
然后选择是否需要安装为一个服务,为了与tar安装的例子统一，我们这里不安装为服务:
![](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/msi_installer/msi_installer_no_service.png)  
对于配置界面，我们使用默认配置:
![](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/msi_installer/msi_installer_configuration.png)  
为了与tar安装例子统一，我们这里不使用任何插件:
![](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/msi_installer/msi_installer_plugins.png)  
点击安装以后，Elasticsearch将会被安装到PC上:
![](https://www.elastic.co/guide/en/elasticsearch/reference/current/images/msi_installer/msi_installer_success.png)  
默认情况下，Elasticsearch会被安装到%PROGRAMFILES%\Elastic\Elasticsearch目录下。可以通过一下方式进入这个目录下的bin文件夹下：
**命令行模式:**
> cd %PROGRAMFILES%\Elastic\Elasticsearch\bin

**PowerShell模式:**
> cd $env:PROGRAMFILES\Elastic\Elasticsearch\bin

启动Elasticsearch节点(单集群)：
> .\elasticsearch.exe

## 成功运行节点
如果所有安装操作都成功，系统界面将会显示如下信息:
> [2016-09-16T14:17:51,251][INFO ][o.e.n.Node               ] [] initializing ...<br/>
[2016-09-16T14:17:51,329][INFO ][o.e.e.NodeEnvironment    ] [6-bjhwl] using [1] data paths, mounts [[/ (/dev/sda1)]], net usable_space [317.7gb], net total_space [453.6gb], spins? [no], types [ext4]<br/>
[2016-09-16T14:17:51,330][INFO ][o.e.e.NodeEnvironment    ] [6-bjhwl] heap size [1.9gb], compressed ordinary object pointers [true]<br/>
[2016-09-16T14:17:51,333][INFO ][o.e.n.Node               ] [6-bjhwl] node name [6-bjhwl] derived from node ID; set [node.name] to override<br/>
[2016-09-16T14:17:51,334][INFO ][o.e.n.Node               ] [6-bjhwl] version[6.4.2], pid[21261], build[f5daa16/2016-09-16T09:12:24.346Z], OS[Linux/4.4.0-36-generic/amd64], JVM[Oracle Corporation/Java HotSpot(TM) 64-Bit Server VM/1.8.0_60/25.60-b23]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [aggs-matrix-stats]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [ingest-common]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [lang-expression]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [lang-mustache]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [lang-painless]<br/>
[2016-09-16T14:17:51,967][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [percolator]<br/>
[2016-09-16T14:17:51,968][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [reindex]<br/>
[2016-09-16T14:17:51,968][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [transport-netty3]<br/>
[2016-09-16T14:17:51,968][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded module [transport-netty4]<br/>
[2016-09-16T14:17:51,968][INFO ][o.e.p.PluginsService     ] [6-bjhwl] loaded plugin [mapper-murmur3]<br/>
[2016-09-16T14:17:53,521][INFO ][o.e.n.Node               ] [6-bjhwl] initialized<br/>
[2016-09-16T14:17:53,521][INFO ][o.e.n.Node               ] [6-bjhwl] starting ...<br/>
[2016-09-16T14:17:53,671][INFO ][o.e.t.TransportService   ] [6-bjhwl] publish_address {192.168.8.112:9300}, bound_addresses {{192.168.8.112:9300}<br/>
[2016-09-16T14:17:53,676][WARN ][o.e.b.BootstrapCheck     ] [6-bjhwl] max virtual memory areas vm.max_map_count [65530] likely too low, increase to at least [262144]<br/>
[2016-09-16T14:17:56,731][INFO ][o.e.h.HttpServer         ] [6-bjhwl] publish_address {192.168.8.112:9200}, bound_addresses {[::1]:9200}, {192.168.8.112:9200}<br/>
[2016-09-16T14:17:56,732][INFO ][o.e.g.GatewayService     ] [6-bjhwl] recovered [0] indices into cluster_state<br/>
[2016-09-16T14:17:56,748][INFO ][o.e.n.Node               ] [6-bjhwl] started

显示没有太多需要说明的，我们可以看到我们的节点名称为6-bjhwl(你显示的可能会不同)，它已经被成功启动，并且被当前集群选做主节点。不用太在意主节点的意义，关键的是我们在一个集群中启动了一个节点。
就像前面所说的，我们可以调整集群以及节点名称，可以通过一下方式实现：
> ./elasticsearch -Ecluster.name=my_cluster_name -Enode.name=my_node_name

同样留意一下HTTP地址 （192.168.8.112）以及端口号(9200),默认情况下，Elasticsearch使用9200做为接收REST API的端口号，这个端口可以是配置的。



<div align="right">
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5(Basic-Concept)"><< 基本概念</a>|
<a href="https://github.com/Ryan1985/ElasticSearchReferences/wiki/%E6%8E%A2%E7%B4%A2%E4%BD%A0%E7%9A%84%E9%9B%86%E7%BE%A4(Exploring-Your-Cluster)">探索你的集群 >></a>
</div>




