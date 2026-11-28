# Codeforces 318 A. **Even Odds**

## **Approach** - 
    -Split numbers into two groups: odd numbers first, followed by even numbers.
    -If k falls in the odd group, print the corresponding odd number (2*k-1).
    -Otherwise, adjust k by the odd group size and print the corresponding even number.

## **Code** -
    
```cpp

#include <bits/stdc++.h>
using namespace std;

  int main() {
  	long long n,k; cin>>n>>k;
  	if(n%2){
  	    if(k<=(n/2)+1) cout<<2*k-1;
  	    else{k=k-(n/2)-1; cout<<2*k;}
  	}
  	else{
  	    if(k<=((n/2))) cout<<2*k-1;
  	    else {k=k-((n/2)); cout<<2*k;}
  	}
  }


```

![Output Screenshot](AvniGoel_28-11-26_Day59.png)
