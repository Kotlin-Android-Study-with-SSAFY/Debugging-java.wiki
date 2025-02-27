Welcome to the Debugging-java wiki!

# Debugging Java Documents

## Project Structure
```
├─ src
│ ├─ com.ssafy.collection 
│ ├─ com.ssafy.object
│ ├─ com.ssafy.exception
│ ├─ com.ssafy.io
│ ├─ com.ssafy.modifier
│ └─ com.ssafy.util // 문제 구성을 위한 Util 객체
└─test
  └─ com.ssafy.test
```

## Problem
### 1. Object Control (`com.ssafy.object` package)

`Person` 객체의 `public boolean equals(Object obj)`, `public int hashCode()` 함수를 적절히 작성하여 `EqualsTest`를 통과하세요.

### 2. Collection (`com.ssafy.collection ` package)

2-1. `Car` 객체의 Comparable 인터페이스 함수를 적절히 구현해서 `SortComparableTest`를 통과하세요.
- 모델명을 기준으로 오름차순 정렬
- 모델명이 같은 경우엔 가격을 내림차순 정렬
- 가격이 같을 경우엔 속도를 오름차순 정렬

2-2. `SortComparatorDebug` 객체의 초기화 함수에서 `PriorityQueue`의 우선순위 기준을 작성하여 `SortComparatorTest`를 통과하세요.
- 가격을 내림차순 정렬
- 가격이 같을 경우엔 모델명를 내림차순 정렬
- 모델명이 같은 경우엔 속도을 오름차순 정렬

### 3. Exception (`com.ssafy.exception` package)
3-1. AgeValidator는 현재 컴파일이 불가능한 상태입니다. `checkAge` 함수를 적절히 수정하여 컴파일이 가능하도록 코드를 수정하세요.<br>
(단, `throw new InvalidAgeException("나이는 18세 이상이어야 합니다.");`부분은 수정 금지)

3-2. 3-1을 수행하고 나니 `checkAgeResult`가 작동하지 않습니다. 함수를 적절히 수정하여 컴파일이 가능하도록 코드를 수정하세요.<br>
(단, `public void checkAgeResult(int age) {`부분은 수정 금지)

3-3. `UncheckedExceptionTest`을 수정하지 않고, 테스트가 정상적으로 종료될 수 있도록 코드를 수정하세요.

### 4. File IO (`com.ssafy.io` package)

### 5. Modifier (`com.ssafy.modifier` package)