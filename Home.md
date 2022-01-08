- [HashMap](#hashmap)
    + [put()](#put)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map의-foreach-쓰는-방법)
    + [getOrDefault()](#getordefault)
- [ArrayList](#arraylist)
  * [2차원 ArrayList선언](#2차원-arraylist선언)
  * [ArrayList와 Vector의 차이](#arraylist와-vector의-차이)

- [PriorityQueue](#PriorityQueue)  
   + [Comparable vs Comparator](#Comparable-vs-Comparator)  
   + [Peek vs Poll](#Peek-vs-Poll)  

[목차 생성 사이트](https://ecotrust-canada.github.io/markdown-toc/)

## HashMap

#### put()

중복된 key는 마지막에 저장된 값으로 업데이트 된다. 

```java
 hash.put(compl, hash.get(compl)-1);
```



## Map

#### Map의 forEach 쓰는 방법 

```java
for( Map.Entry<String, Integer> entry : hash.entrySet() ) { 

	entry.getKey();
	entry.getValue();

}
```
#### getOrDefault()

\- 찾는 키가 존재한다면 찾는 키의 값을 반환하고 없다면 기본 값을 반환하는 메서드

```java
getOrDefault(Object key, V DefaultValue)
```

```java
 hash.put(parti, hash.getOrDefault(parti,0)+1);
```

## ArrayList

### 2차원 ArrayList선언
```java
    ArrayList<Integer>[] edge =new ArrayList[N+1];
    for(int i=0; i<=N; i++) {
      edge[i] = new ArrayList<>();
   }
```
### ArrayList와 Vector의 차이
Vector는 쓰레드마다 하나만 생성해서 쓰레드에 안전하다. 대신 매번 동기화가 이루어지므로 단일 쓰레드일 경우 ArrayList가 빠르다. 
기본적인 기능은 ArrayList와 Vector가 동일함 


## PriorityQueue

### Comparable vs Comparator
#### `Comparable`
Comparable<> 인터페이스를 implements 하고 compareTo 함수 override 필요
기본적으로 적용되는 정렬 기준 이 되는 메서드를 정의하는 인터페이스
return 1인 경우 순서 보존. 0이거나 -1인경우 두 값 swap

#### `Comparator`
Comparator<> 인터페이스를 implements 한 후 compare() 메서드 override 필요
기본 정렬 기준과 다르게 정렬 하고 싶을 경우 사용하는 인터페이스
return 1인 경우 순서 swap . 0이거나 -1인경우 두 값 순서 보존

### Peek vs Poll
`peek` : 확인 ( 지우지 않음)  
`poll` : 반환하면서 꺼냄 