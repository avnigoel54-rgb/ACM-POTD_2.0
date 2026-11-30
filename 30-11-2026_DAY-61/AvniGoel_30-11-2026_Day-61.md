# Codeforces 424 A. **Squats**

## **Approach** - 
    -Count the number of uppercase X characters and calculate the changes needed to make both groups equal.
    -If X is in excess, convert extra X to x; otherwise, convert x to X.
    -Print the minimum number of changes and the modified string.

## **Code** -
    
```cpp


#include <bits/stdc++.h>
using namespace std;

  int main() {
      int n; cin >> n;
  
      string s; cin >> s;
  
      int cnt = 0;
      for (char c : s) {
          if (c == 'X') cnt++;
      }
      int changes = abs(cnt - n/2);
      if (cnt > n/2) {
          for (int i = 0; i < n && cnt > n/2; i++) {
              if (s[i] == 'X') {
                  s[i] = 'x';
                  cnt--;
              }
          }
      }
      else {
          for (int i = 0; i < n && cnt < n/2; i++) {
              if (s[i] == 'x') {
                  s[i] = 'X';
                  cnt++;
              }
          }
      }
  
      cout << changes << endl << s << endl;
      return 0;
  }


```

![Output Screenshot](AvniGoel_30-11-26_Day61.png)
