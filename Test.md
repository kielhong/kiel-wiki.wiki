# Frameworks, Libraries
* Junit : https://junit.org/junit5/
* Mockito : https://site.mockito.org/
* AssertJ : https://assertj.github.io/doc/
* Kotest : https://kotest.io/
* MockK : https://mockk.io/
* SpringMockK : https://github.com/Ninja-Squad/springmockk
* Spock : https://spockframework.org/spock/docs/2.3/index.html
* JaCoCo : https://github.com/jacoco/jacoco
* Kover : https://github.com/Kotlin/kotlinx-kover

# Test Fixture
* Gradle test fixtures : https://docs.gradle.org/current/userguide/java_testing.html#sec:java_test_fixtures 

# Kover (Code Coverage)
* kover : https://github.com/Kotlin/kotlinx-kover
  * [0.6.x -> 0.7.0 Migration Guide](https://github.com/Kotlin/kotlinx-kover/blob/main/kover-gradle-plugin/docs/migrations/migration-to-0.7.0.md)
  * [0.7.x -> 0.8.0 Migration Guide](https://github.com/Kotlin/kotlinx-kover/blob/main/kover-gradle-plugin/docs/migrations/migration-to-0.8.0.md)

# Kotest
## Kotest Gradle Plugin
* https://github.com/kotest/kotest-gradle-plugin?tab=readme-ov-file
* 신규 task -> `./gradlew kotest`
* output 을 좀 더 읽기 쉬운 형태로 제공
* kotest 5.5.5 부터 추가된 듯

# Mockk
## static method 테스트
> [!NOTE]
> extension으로 추가된 mehtod는 statically 적용됨 \
> https://kotlinlang.org/docs/extensions.html#extensions-are-resolved-statically

해당 method를 mockkStatic을 이용해서 mock으로 만든다
```
mockkStatic(ProductJpaRepository::findByShopId)
every { productJpaRepository.findByShopId(any(), any(), any()) } returns emptyList()
unmockkStatic(ProductJpaRepository::findByShopId)
```