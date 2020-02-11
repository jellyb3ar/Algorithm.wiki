* List Sort
```
Collections.sort(ans, new Comparator<Ans>() {
				@Override
				public int compare(Ans o1, Ans o2) {
					if(o1.x*o1.y < o2.x*o2.y) { // 곱 크기로 비교
						return -1;
					}
					else if(o1.x*o1.y == o2.x*o2.y) { 같을 때 x값으로 비교
						return o1.x<o2.x ? -1: 1;
					}
					return 1;
					
				}
			});
```