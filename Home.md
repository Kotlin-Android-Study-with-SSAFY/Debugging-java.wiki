Welcome to the Debugging-java wiki!

# Debugging Java Documents

## Project Structure
```
├─ src
│ ├─ com.ssafy.collection 
│ ├─ com.ssafy.equals
│ ├─ com.ssafy.exception
│ ├─ com.ssafy.io
│ ├─ com.ssafy.modifier
│ └─ com.ssafy.util // 문제 구성을 위한 Util 객체
└─test
  └─ com.ssafy.test
```

## Problem
1. Object Control (`com.ssafy.equals` package)

`Person` 객체의 `public boolean equals(Object obj)`, `public int hashCode()` 함수를 적절히 작성하여 `EqualsTest`를 통과하세요.

2. Collection (`com.ssafy.collection ` package)

2-1. `Car` 객체의 Comparable 인터페이스 함수를 적절히 구현해서 `SortComparableTest`를 통과하세요.
- 모델명을 기준으로 오름차순 정렬
- 모델명이 같은 경우엔 가격을 내림차순 정렬
- 가격이 같을 경우엔 속도를 오름차순 정렬

2-2. `SortComparatorDebug` 객체의 초기화 함수에서 `PriorityQueue`의 우선순위 기준을 작성하여 `SortComparatorTest`를 통과하세요.
- 가격을 내림차순 정렬
- 가격이 같을 경우엔 모델명를 내림차순 정렬
- 모델명이 같은 경우엔 속도을 오름차순 정렬

3. Exception (`com.ssafy.exception` package)

4. File IO (`com.ssafy.io` package)

5. Modifier (`com.ssafy.modifier` package)