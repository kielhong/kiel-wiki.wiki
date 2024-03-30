## MockMvc kotlin Dsl 과 Spring Rest docs
https://github.com/spring-projects/spring-restdocs/issues/677 \
`document` 대신 `handle(ResultHandler)` 를 추가해줘야 처리 가능
```
mockMvc.get("/hello")
    .andExpect {
       status { isOk }
    }.andDo {
       handle(document("home"))
    }
```