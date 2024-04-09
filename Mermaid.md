* https://mermaid.js.org/
## Pie Chart
```mermaid
pie title 나의 하루
    "Sleep" : 7
    "Work" : 8
    "식사" : 1.5
    "출퇴근" : 1.5
    "운동" : 1
    "기타" : 5
```

## Sequence Diagram
```mermaid
sequenceDiagram
    actor User
    User->>Apple Store: Hello World, how are you?
    Apple Store->>User: Great!
    User->>Service: 영수증 티켓
    Service->>Apple Store: 영수증 검증
    Apple Store->>Service: Valid!
    Service->>DB: Save Data
```