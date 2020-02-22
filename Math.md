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