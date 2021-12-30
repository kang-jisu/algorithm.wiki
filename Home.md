- [HashMap<K,V>](#hashmap-k-v-)
    + [put()](#put--)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map--foreach------)
    + [getOrDefault()](#getordefault--)

- [HashMap<K,V>](#hashmap-k-v-)
    + [put()](#put--)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map--foreach------)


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

