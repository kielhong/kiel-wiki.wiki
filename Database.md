# Concept
## Inverted Index
* 어떤 내용과 그것의 위치를 매핑한 자료구조
* https://www.baeldung.com/cs/indexing-inverted-index

![inverted index structure example](https://www.baeldung.com/wp-content/ql-cache/quicklatex.com-283cfd0b62d1ce025b4d9951e1cd6fdd_l3.svg)

* MySql 은 [InnoDB Full-Text Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-fulltext-index.html)로 제공
* PostgreSQL는 [Generalized Inverted Index](https://www.postgresql.org/docs/current/gin-intro.html)로 제공
---
# SQL
## SQL Standard
* [SQL Standard 히스토리 요약](https://learnsql.com/blog/history-of-sql-standards)
* [SQL 별 Date time funtion](https://en.wikibooks.org/wiki/SQL_Dialects_Reference/Functions_and_expressions/Date_and_time_functions)
  * 현재 시각 : `CURRENT_TIMESTAMP`
  * 날짜 추가 : `arg1 +- interval N days`
  * 타입 전환 : `CAST (x AS STRING)`

## MySql binary vs varbinary
* https://dev.mysql.com/doc/refman/8.4/en/binary-varbinary.html
* 주의 `When BINARY values are stored, they are right-padded with the pad value to the specified length.`
* UUID 저장시 binary 타입으로 할 경우 binary(16)으로 지정 필요
---
# Product
## H2 Database
### Range Table
* 링크 : https://www.h2database.com/html/systemtables.html
* 설명 : range 테이블은 start 부터 end 까지 값을 반환하는 system table 이다.
for loop 역활을 할 수 있다.

```
SELECT X FROM SYSTEM_RANGE(1, 10);
-- 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
SELECT X FROM SYSTEM_RANGE(1, 10, 2);
-- 1, 3, 5, 7, 9
```

###