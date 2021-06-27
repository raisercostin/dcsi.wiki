Data Structures
- In Memory
  - List
  - Hashmap
- Off Memory
  - Iterator
  - Iterable

Commons
- money & double & BigDecimal
  - Double should be used on engineering computations but even then the precision might play games on us
  - Is best to have a system where you know for sure what is the mandatory precision
    - infinite precision numbers: BigInteger & BigDecimal
      - CONS: slow
    - fixed precision?
  - https://stackoverflow.com/questions/3413448/double-vs-bigdecimal
  - http://java-performance.info/bigdecimal-vs-double-in-financial-calculations/
  - https://dzone.com/articles/never-use-float-and-double-for-monetary-calculatio