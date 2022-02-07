<b>자료구조</b>
- [HashMap](#hashmap)
    + [put()](#put)
- [Map](#map)
    + [Map의 forEach 쓰는 방법](#map의-foreach-쓰는-방법)
    + [getOrDefault()](#getordefault)
    + [computeIfAbsent()](#computeIfAbsent)
- [HashSet](#hashSet)
    + [add()](#add)
- [ArrayList](#arraylist)
  * [2차원 ArrayList선언](#2차원-arraylist선언)
  * [ArrayList와 Vector의 차이](#arraylist와-vector의-차이)

- [PriorityQueue](#PriorityQueue)  
   + [Comparable vs Comparator](#Comparable-vs-Comparator)  
   + [Peek vs Poll](#Peek-vs-Poll)

<b>알고리즘</b>  
- [Dijkstra Algorithm](#다익스트라)
- [Disjoint Set](#Disjoint-Set)
- [Topological Sort](#위상정렬)
- [조합](#조합)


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

#### computeIfAbsent()
Key값에 해당하는 value가 존재한다면 가져와서 사용하고 없다면 새로 만들어준다.
```java
map.computeIfAbsent(key, s-> new ArrayList<>());
```


## HashSet

#### add()

HashSet에 인자로 전달된 아이템을 저장하고, HashSet에 존재하지 않는 아이템이라면 true, 존재하는 아이템이라면 false를 리턴합니다.


```java
if(reportedArr.get(reporting[0]).add(reporting[1]))
   reportedCnt.put(reporting[1], reportedCnt.get(reporting[1])+1);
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

<br/>  
<hr/>

### 다익스트라
음의 가중치가 없는 그래프의 한 노드에서 모든 노드까지의 최단거리를 구하는 알고리즘  
<b>알고리즘 로직</b>
- 방문하지 않은 노드 중에서 가장 비용이 적은 노드 선택 (그리디)  
- 해당 노드로부터 갈 수 있는 노드들의 비용을 갱신 (DP)  

<b>구현 방법</b>
초기화는 `Integer.MAX_VALUE`(매우 큰 값)  
- 인접 행렬  
방문 여부 체크 용 배열 , 각 노드까지의 최소 비용 저장할 배열 필요   
1. 배열을 한번씩 돌며 방문하지 않는 노드중 최소비용을 찾는다. (N)  
2. 최종 선택된 노드를 방문처리 한다.  
3. 해당 선택 노드를 기준으로 인접 노드의 최소 값을 갱신한다 (N)  
- 우선순위 큐  
갱신된 노드를 제외하고는 모두 INF값을 가지므로 방문여부를 고려해줄 필요가 없어진다.   
최대는 간선 수 만큼의 연산이 일어난다.   
우선순위큐에서 추출한 노드와 이미 저장된 최소 비용 배열을 비교해 큐의 값이 크면 스킵해주어야한다 (방문 여부 체크 안하는 대신 이 로직이 필요하다)  

<b>우선순위 큐 선언하면서 비교함수 커스텀하는법</b>. 
```java
pq = new PriorityQueue<Edge>((o1,o2) -> Integer.compare(o1.weight, o2.weight));
```


### Disjoint Set
> 분리 집합, Union Find
교집합이 존재하지 않는 둘 이상의 집합을 말한다. 서로 구분되어야 하는 데이터 집합을 다룰 때 유용하다.

<b>find(int a) </b>
```java
  if( a== parent[a] ) return a; // 부모가 없다면 자신이 조상
  else return parent[a] = find(parent[a]); // 최종 조상 탐색하며 거쳐가는 경로의 요소들을 조상 바로 밑에 붙여준다 (1)
```
- (1)번 과정을 통해 트리의 depth가 줄어들면서 연산이 NlogN시간에 진행되게 할 수 있다. 

<b>Union(int a, int b)</b>
```java
  int parentA = find(a);
  int parentB = find(b);
  if(parentA != parentB ) {
    parent[b] = a;
    size[a] += size[b];
    size[b] = 1;
  }
```
  
### 위상정렬
순서가 정해져있는 작업을 차례로 수행해야할 때 순서를 결정해주기 위해서 사용되는 알고리즘
`indegree[i]==0`인 작업만 queue에 넣어주며 다음 작업을 찾고, 다시 indegree가 0이되는게 있으면 queue에 넣고..반복
시간복잡도는 O(V+E)로 노드와 간선 개수만큼만 걸리는 알고리즘이다.

#### Citical path(임계경로)

방향그래프에서 어떤 정점까지 도달하는데 가장 오래걸리는 경로를 의미한다. 가장 오래걸리는 경로를 구한다면 **가능한 모든 경로가 해당 경로의 거리나 시간 이내로 마칠 수 있다는 것을 보장**하기 때문에 의미있는 값이다.

<b>알고리즘 전략<b/>

1. 시작 도시에서 출발하여 도착 도시로 모두가 도착하는데 걸리는 최소시간
선후관계가 있기 때문에 앞선 작업들 중 가장 긴 소요시간이 해당 작업을 시작할 수 있는 시간이다.

2. 쉬지 않고 달려야하는 도로의 개수
해당 도로가 최대 시간 경로에 포함되어 있기 때문에, 쉬엄쉬엄 지나갈 수 없음을 의미한다.
시자도시에서 도착도시로의 최대 소모시간 경로에 있는 모든 도로의 수를 세어준다.
역방향으로 진행하며 해당 도시에서 소요시간이 해당도시의 max - 선수도시의 max가 아니라면 해당 경로가 아닐것이다. 
   
### 조합

N개의 숫자에서 r개의 수를 순서 없이 뽑는 경우

nCr

- `n-1Cr-1 + n-1Cr`

- `n! /( (n-r)! * r!)`

  하나의 원소를 선택할 경우 + 하나의 원소를 선택하지 않을 경우를 나타낸다.

  예를들어 (1,2,3)중에 2개를 뽑는 조합 3C2는

  - 1을 뽑는 경우 - 나머지 (2,3)에서 1개 : 
    - 2를 뽑는 경우  : 1,2
    - 2를 뽑지 않는 경우 - 3 : 1,3
  - 1를 뽑지 않는경우 - 나머지 (2,3)에서 2개 : 2,3

#### 백트래킹
```java
  static void permutation(int depth, int r) {

        if (r == 0) {
            for (int i = 1; i <= N; i++) {
                if (visit[i] == 1) System.out.print(i + " ");
            }
            System.out.println("");
            return;
        }
        for (int i = depth; i <= N; i++) {
            visit[i] = 1;
            permutation(i + 1, r - 1);
            visit[i] = 0;
        }
    }
```

#### 재귀
```java
    static void recursive(int depth, int r) {
        if( r==0 ){
            for (int i = 1; i <= N; i++) {
                if (visit[i] == 1) System.out.print(i + " ");
            }
            System.out.println("");
            return;
        }
        if(depth == N+1) {
            return ;
        }
        visit[depth]=1;
        recursive(depth+1, r-1);
        visit[depth]=0;
        recursive(depth+1, r);
    }
```