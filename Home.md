Welcome to the data-integration wiki!



# Concepts
## Stream vs Batch
- Streaming format: for sending an arbitrary length sequence. like iterator with lazy execution in yield
  - Pros
    - The most real-time. 
  - Cons
    - > The format must be processed from start to end, and does not support random access
    - For statistics, it needs windowing, cursor in stream analytics
- Batch format: for serializing a fixed number of record batches. Supports random access
  - aka. File format
  - It is very useful when used with memory maps
## Data integration vs ETL
- [data integration vs ETL](https://www.techrepublic.com/article/data-integration-vs-etl/#different)
   - Data integration = ETL + DataWarehouse
- [HevoData point ofview](https://hevodata.com/learn/data-integration-vs-etl/)
   - ETL is a specific type of data integration

## Data wrangling
aka. Data munging, Data 
- It means data transform
- It closely aligned with ETL