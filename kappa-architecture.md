- 不只是流批一体，而是划批为流
- 它可以先读取数据库全量数据同步到数仓中，然后自动切换到增量模式，通过 CDC 读 Binlog 进行增量和全量的同步
- AWS Aurora的migration也采用了类似的思想
- Proposed by Jay Kreps @Confluent, simplifies the Lambda approach 
- Treating both real-time and batch processing as **stream processing**

# drawback
Costly infrastructure with scalability issues: 
- Storing big data in an event streaming platform can be costly. 
- Solutions
  - use data lake approach from your cloud provider (like [AWS](https://nexocode.com/blog/posts/top-benefits-of-aws-cloud-computing/) S3 or GCP Google Cloud Storage).
  - Another common approach for big data architecture is building a “streaming data lake” with Apache Kafka as a streaming layer and object storage to enable long-term data storage.