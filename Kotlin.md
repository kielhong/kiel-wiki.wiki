## filter
Before
```
val predicate: (Int) -> Boolean = {
    it % 2 == 0 ||
    it % 3 == 0 ||
    it % 5 == 0
}

(1..30)
    .filter(predicate)
    .forEach { println(it) }
```
After
```
val predicate = listOf(
    { num: Int -> num % 2 == 0 },
    { num: Int -> num % 3 == 0 },
    { num: Int -> num % 5 == 0 },
)

(1..30)
    .filter { num -> predicate.any { it(num) } }
    .forEach { println(it) }
```

복수개의 condition 을 or 조합일 경우 any, and 조합일 경우 all.
condition이 여러 개일 수록 가독성이 높아진다.

## JpaRepository method 짧게 만들기
extension function 을 이용한다
```
interface CustomJpaRepository : CrudRepository<CustomJpaEntity, String> {
    fun veryVeryLongAndComplexMethodName(shopId: String, offset: String, sort: Sort, limit: Limit): List<CustomJpaEntity>
}

fun ProductJpaRepository.findByShort(shopId: String, offset: String, limit: Int) =
    veryVeryLongAndComplexMethodName(shopId, offset, Sort.by(Sort.Direction.DESC, "id"), Limit.of(limit))
```
