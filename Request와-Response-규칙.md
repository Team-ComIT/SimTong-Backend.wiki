
## 🎯 Request와 Response를 처리하는 규칙입니다.

### 1. 모든 Request 객체는 Data 객체와 toData 함수를 만든다.

* WebAdapter는 Request의 인자를 알 필요가 없어진다.

---

### 2. 모든 인자를 Data로 묶으지 않아도 된다.

* Java에서는 Builder 패턴을 사용하기 위해 객체로 넘겼었지만 Kotlin은 함수 인자를 매핑 가능하다.
그러므로 execute 함수 자체가 Data 객체가 되는 것이다.

---

### 3. data class의 인자 해제를 자주 사용하지 않는다.

* 인자 해제는 변경에 대처가 힘들고, 자체적으로 인자 해제로 인한 실수 방지가 어렵다.
* data class의 인자가 정말 자주 사용될 경우에만 사용하기로 하자

---

### 4. Response를 생성할 때 let을 잘 사용하자

* Response의 인자가 한 개일 때 메서드참조 이용
```kotlin
return data.let { Response(it.data1) }

                ↓

return data.let(::Response)
```
 
* Response 필요 데이터 종류가 한 종류일 땐 let 사용
```kotlin
return data.let {
    Response(
        data1 = it.data1,
        data2 = it.data2
    )
}
```

* Response 필요 데이터 종류가 여러 종류일 땐 let 사용 X
```kotlin
return Response(
    data1 = data1,
    data2 = data2
)
```

