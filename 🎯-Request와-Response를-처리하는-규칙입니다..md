### 1. 모든 Request 객체는 Data 객체와 toData() 함수를 만든다.

* WebAdapter는 Request의 인자를 알 필요가 없어진다.

---

### 2. Data Class의 인자 해제를 자주 사용하지 않는다.

* 인자 해제는 변경에 대처가 힘들고, 자체적으로 인자 해제로 인한 실수 방지가 어렵다.
* data class의 인자가 정말 자주 사용될 경우에만 사용하기로 하자

---

### 3. Response를 생성할 때 let을 잘 사용하자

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

