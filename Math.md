* GCD
```
public static long gcd(long a, long b) {
		long tmp;
		while(b>0) {
			tmp = b;
			b = a%b;
			a = tmp;
		}
		return a;
	}
```

* Prime Number
```
public static void getPrime() {
		// 소수이면 0, 아니면 1. 
		prime_check[1] = 1;
		
		for(int i = 2; i<=100000; i++) {
			for(int j = 2; i*j<=100000; j++) {
				if(prime_check[i*j]==1)
					continue;
				else {
					prime_check[i*j] =1;
				}
			}
		}
		//System.out.println(Arrays.toString(prime_check));
		for(int i = 1; i<=100000; i++) {
			if(prime_check[i]==0) {
				primeL.add(i);
			}
				
		}
	}
```