# Week1

### 별찍기 code review

- string 연산 from `sungwoopark95_0x02_BOJ2444`

  `string(n, ‘c’)`

  string class를 사용하여 `char`를 여러번 입력하고 싶을 때, 반복횟수 `n`과 반복을 원하는 문자`c`를 차례대로 넣어주면 된다.

  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  
  int main() {
      cout << string(5, '!') << endl;
      return 0;
  }	
  ```

  ```cpp
  //output
  // !!!!!
  ```

  위와 같이 코드를 작성하면 `!!!!!` 이렇게 `!`가 다섯 번 출력된다. 그런데 주의할 점은 argument의 순서를 바꿔 넣으면 안된다는 점이다.

  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  
  int main() {
      cout << string('!', 5) << endl;
      int x = '!';
      char y = 5;
      cout << x << endl;
      cout << y << endl;
      return 0;
  }
  ```

  ```cpp
  //output
  // ║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║
  //33
  //║
  ```

  순서를 바꿔서 입력하면 `║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║║` 이렇게 전혀 예상치 못한 출력값이 나온다. 그 이유는 순서를 바꿔 입력할 경우, `!`를 ascii 코드를 통해 문자는 숫자로 숫자는 문자로 compiler가 해석하여 출력해주기 때문이다. 그 결과 `║`라는 문자가 33번 출력된다.

  **code**

  ```cpp
  #include <iostream>
  using namespace std;
  
  int main() {
      int num;
      cin >> num;
  
      for (int i=1;i<=num;i++) {
          cout << string(num-i, ' ');
          cout << string((2*i)-1, '*') << endl;
      }
      for (int i=num-1;i>=1;i--) {
          cout << string(num-i, ' ');
          cout << string((2*i)-1, '*') << endl;
      }
  
      return 0;
  }
  ```

  문제에서 이 방법을 사용하면 `2n-1`개의 줄을 관통하는 전체 규칙보다는 한줄씩 출력되는 부분의 규칙만 신경쓰면 되므로 좀 더 쉽게 문제에 접근할 수 있었다.

  

- 3항연산자 from `FallingStar_0x02_BOJ2446`

  3항 연산은 `if`문의 축약형으로 파이썬에서도 많이 사용했었는데, cpp에서도 사용이 가능하다.

   `condtion` **?** `true output` **:** `false output`

  조건문과 물음표를 작성한 후,  조건문이 참일 시 나올 output과 거짓일 시 나올 output을 한 줄로 정의내릴 수 있다.

  ```
  7==5 ? 4 : 3
  ```

  예를 들어, 위와 같은 코드가 주어진다면, 7과 5는 다르므로 condition은 false이다. 따라서  결과는 3으로 결정된다.

  **code**

  ```cpp
  #include <iostream>
  
  using namespace std;
  
  int main() {
      cin.tie(0);
      ios::sync_with_stdio(0);
      int N;
      cin >> N;
      for (int i=1; i <2*N; i++) {
          for (int j=0; j<(i<=N? i-1:2*N-i-1); j++) cout << " ";
          for (int k=0; k<(i<=N? 2*N-2*i+1:2*(i-N)+1); k++) cout << "*";
          cout << "\n";
      }
      return 0;
  }
  ```

  코드에서는 for문에서 initialization인자의 condition을 정할 때 사용했다. `2N-1`개의 줄을 출력할 때, 이렇게 사용하면 N을 기준으로 그보다 클 때와 작을 때를 main의 함수의 namespace에서 따로 if문을 작성해줄 필요 없이 for문의 namespace에서 작성할 수 있다.  코드의 효율측면에서 변화는 없지만 숏코딩이 가능하다.

### SWAP

- `<algorithm>` stl의 function 중 하나

- 2개의 argument를 받아서 그 값을 서로 바꿔줌

```cpp
// swap algorithm example
#include <algorithm>    // std::swap

int main () {

  int x=10, y=20;                              // x:10 y:20
  std::swap(x,y);                              // x:20 y:10                   
  return 0;
}
```

