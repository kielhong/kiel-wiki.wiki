
# Spring Restdocs 
## Links
* Spring Restdocs : https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/
* asciidoctor : https://docs.asciidoctor.org/asciidoctor/latest/
* asciidoctor gradle plugin : https://github.com/asciidoctor/asciidoctor-gradle-plugin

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

