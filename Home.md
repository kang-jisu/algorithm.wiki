- [HashMap<K,V>](#hashmap-k-v-)
    + [put()](#put--)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map--foreach------)
    + [getOrDefault()](#getordefault--)
- [ArrayList](#arraylist)
  * [2차원 ArrayList선언](#2---arraylist--)
  * [ArrayList와 Vector의 차이](#arraylist--vector----)
- [HashMap<K,V>](#hashmap\<K\,V\>)
    + [put()](#put)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map의-foreach-쓰는-방법)
    + [getOrDefault()](#getordefault())
- [ArrayList](#arraylist)
  * [2차원 ArrayList선언](#2차원-arraylist선언)
  * [ArrayList와 Vector의 차이](#arraylist와-vector의-차이)

[목차 생성 사이트](https://ecotrust-canada.github.io/markdown-toc/)

## HashMap<K,V>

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