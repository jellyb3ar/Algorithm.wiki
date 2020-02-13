* Map
```
public class MapApiTest {
	public static void main(String[] args) {
		useMap(new HashMap<>());
		useMap(new LinkedHashMap<>()); // 들어온 순서에 의해
		useMap(new TreeMap<>());  // key값에 의해 나옴
		
		}
	public static void useMap(Map<Integer, String>map) {
		int [] arr = {-1,-1,0,2,-2,1};
		for(int i : arr) {
			//map 에 데이터 추가
			map.put(i,Integer.toString(i));
		}
		
		// HashMap -키 중복 X, 순서 X, (value는 중복됨!!)
		System.out.println(map.getClass().getName()+" : "+map);
		
		//key와 value 따로 유사한 기능 제공
		Set<Integer>keys = map.keySet();
		for(Integer key : keys) {
			System.out.println("for : "+key+" : "+map.get(key));
		}
		
		
		Collection<String> vals = map.values();
		
		// Map 데이터 하나 하나씩 순회해서 씀
		Set<Entry<Integer, String>> entrys = map.entrySet();
		for(Entry<Integer,String> ent: entrys) { 
			System.out.println(ent.getKey()+" : "+ent.getValue());
		}
		
		if(map instanceof TreeMap) {
			TreeMap<Integer, String> tmap = (TreeMap<Integer,String>)map;
			// key를 기준으로하는 다양한 검색 기능
			System.out.println("Head : "+tmap.headMap(0));
			System.out.println("Head : "+tmap.tailMap(0));
			System.out.println("sub : "+tmap.subMap(-1, 1));
		}
	}
}

```

* Set
```
public class SetApiTest {
	public static void useSet(Set<String> set) {
		// add
		set.add("My");
		set.addAll(Arrays.asList("My","Dreams","Come","True"));
		System.out.println(set.getClass().getName()+" : "+set);
		
		for(String str:set) {
			System.out.println("for: "+str);
		}
		
		
		
		System.out.println(set.size()+" : "+set.contains("Hello")+set.isEmpty()+" : " + set.remove("Hello"));
		Object arr[] = set.toArray();
		
		if(set instanceof TreeSet) {  // 트리셋은 소팅과 관련된 것들 & 검색 기능 제공
			TreeSet<String> tset = (TreeSet) set;
			System.out.println("Test 보다 앞에 있는 녀석들" + tset.headSet("Test"));
			System.out.println("Test 보다 뒤에 있는 녀석들" + tset.tailSet("Test"));
			System.out.println(tset.subSet("Done", "Test"));
			
			System.out.println(tset.first()+" : "+tset.pollFirst());
		}
		
	}
	public static void main(String[] args) {
		useSet(new HashSet<>());
		// Hash Set은 중복 , 순서가 없다.
		useSet(new LinkedHashSet<>());
		// data는 중복 안됨 / 들어간 순서대로 나옴.
		useSet(new TreeSet<>());
		// 알파벳의 오름차순으로 정렬!
		
		//중복되지 않은 것 뽑기 -> Hash를 사용해도 가능!
		//정렬 다시 할려면 TreeSet에서 Comparator
	}
}

```