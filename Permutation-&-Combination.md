* Permutation
```
public static void makePermutation(int r, char[] temp, int ti, boolean[] visited) {
		if(ti == r) {
			System.out.println(Arrays.toString(temp));
			return;
		}
		else {
			for(int i = 0; i< chars.length; i++) {
				if(!visited[i]) {
					visited[i] = true;
					temp[ti] =chars[i];
					makePermutation(r,temp,ti+1,visited);
					visited[i] = false;
				}
			}
		}
	}
```

* Combination
```
public static void makeCombination(int r,char[] temp, int ti, int start) {
		if(ti == r) {
			System.out.println(Arrays.toString(temp));
			return;
		}
		else {
			for(int i = start; i< chars.length; i++) {
					temp[ti] =chars[i];
					makeCombination(r,temp,ti+1,i+1);	
			}
		}
	}
```


```
makePermutation(r,new char[r],0,new boolean[chars.length]);
makeCombination(r,new char[r],0,0);
```