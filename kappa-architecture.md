流批一体
- 它可以先读取数据库全量数据同步到数仓中，然后自动切换到增量模式，通过 CDC 读 Binlog 进行增量和全量的同步
- AWS Aurora的migration也采用了类似的思想

