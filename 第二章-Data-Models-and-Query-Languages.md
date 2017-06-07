## 数据模型和查询语言

### Relational Model Versus Document Model
关系模型vs文档模型（这一节不会全面比较关系数据库和文档型数据库，只是从数据模型上比较）

`The goal of the relational model
was to hide that implementation detail behind a cleaner interface`

理解这一点很重要，这是关系数据库和SQL总是捆绑在一起的原因。SQL作为关系数据库的接口，将功能暴露给用户，而隐藏数据库的具体实现。

NOSQL希望提供
* 比传统关系数据库更好的扩展性（因为关系模型的限制，关系数据库的扩展性有极限。这是本书后面深入讨论的主要内容）
* 更多开放和免费的选择（想想Oracle的价格吧。。。）
* 传统关系数据库不能很好支持的查询模式（解决你在使用SQL时碰到的困难）
* 动态数据模型

### The Object-Relational Mismatch
对象和关系模型的不匹配

按照范式去设计的数据库与对象模型是完全不匹配的。关系数据库要把对象normalize到多个表里，通过外键体现对象/对象和属性间的关系。涉及到关系的时候，基于对象的程序往往要执行额外的操作。我这里不再累述具体案例

需要指出的是，很多数据库出于商业目的，只宣传自己模型的好处，而忽略产品的局限甚至有意误导用户（例如，Mongodb非常适合一对多关系，但多对一和多对多的使用有限制，因为没有join。但是文档中会花大量篇幅指导读者如何强行使用多对一和多对多，而闭口不提如果用户可以根据自己的数据关系考察一下其它选择）。任何数据库都有自己擅长和不擅长的方面，这正是本书希望读者深入了解的

### Which data model leads to simpler application code?

对有经验的读者来说，下述结论不言自明。我也不再引用书中的分析
`For highly`
`interconnected data, the document model is awkward, the relational model is accept‐`
`able, and graph models are the most`
`natural.`
对内部关系紧密的数据，文档模型很尴尬，关系模型还行，而图模型最好
（突然爆出来个图模型？我稍微分析下）

对评论-用户-商品-店铺这样一个模型

文档模型的建模和关系模型相似，合并讨论。
`评论有作者，有对象（商品），商品有店铺，店铺有所有者`
`关系模型中每种关系都是一个外键，可以想见有如下表`
`用户表，商品表（外键到店铺），店铺表（外键到用户），评论表（外键到用户和商品）`
`如果关系再复杂一点，例如评论可以对商品，也可对用户或店铺，评论表就要加上两个外键，总共包含4个外键，其中三个中有且只有一个不为空。也可以再建独立的中间表，但是外键的数目只会更多`
显而易见，数据间的关系是难以维护的，复杂的（三个中有且只有一个不为空）限制更难以实现

图模型的关系是抽象的，任何对象（表）之间都可以建立任何逻辑的关联，所以在关系比较复杂的时候可以考虑图数据库

### Schema flexibility in the document model （schemaless）
事实上Schemaless是伪命题。因为业务程序显然不能处理自身不理解的数据。对业务程序来说数据总是有schema的。Schemaless的作用顶多是减少schema变更带来的麻烦

一般来说，固定的schema更利于开发，除非：
1. 你有很多数据类型，难以静态映射到数据库
2. 你不能定义数据模型（例如使用第三方接口时）

### Data locality for queries
文档模型在数据天然适用时更快一些，因为只需要在一个地方读取数据，但是
1. 如果只需要读大文档的一部分
2. 如果只需要写大文档的一部分
显然这样的情况下资源难以合理利用

### Convergence of document and relational databases
简要说，双方都试图吸取对方的长处
Mysql，Postgresql，DB2都支持JSON，rethinkdb内嵌join的支持，mongodb通过驱动支持join……

## Query Languages for Data

imperative vs declarative 命令式 vs 声明式

常用的编程语言基本都是命令式的，代码转换为指令集由解释程序执行。声明式的典型就是CSS，SQL

命令式的代码难以并行处理（每条指令按顺序执行），而声明式的代码可以由处理程序按任意合适的方式处理。

所以，在数据库中，命令式代码通常用来定制数据处理逻辑（如触发器，存储过程），而声明式语言用来查询数据

MapReduce Querying

大数据处理时常用的方式。可以将执行分布到集群上。本书对此讨论不多，我也不细致说明了

