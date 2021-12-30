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
