# 谓词下推 predicate push down

将尽可能多的判断更贴近数据源，以使查询时能跳过无关的数据，显著地减少数据传输或计算的开销。


## SQL场景
- 在SQL优化上来说，将查询语句中的过滤表达式计算尽可能下推到距离数据源最近的地方，以尽早完成数据的过滤， 再做聚合等操作。
- 在SQL中，谓词就是返回boolean值即true和false的函数，或是隐式转换为bool的函数。
  - SQL中的谓词主要有 LIKE、BETWEEN、IS NULL、IS NOT NULL、IN、EXISTS