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

## MockMvc kotlin Dsl 과 Spring Rest docs
https://github.com/spring-projects/spring-restdocs/issues/677 \
`document` 대신 `handle(ResultHandler)` 를 추가해줘야 처리 가능
```
mockMvc.get("/hello")
    .andExpect {
       status { isOk }
       content {
            string(containsString("Hello, World"))
        }
    }.andDo {
        handle(document("home"))
    }
```