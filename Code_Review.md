# Week1

## 별찍기 code review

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

## SWAP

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





# Week2

## Range-based FOR loop

C++11 이후에 추가된 FOR 루프의 문법이다. Default 컴파일러의 버전을 잘 확인하도록 한다.

문법은 `for ( declaration : range ) statement ;` 형태이다. 특정 배열 요소를 순서대로 하나씩 뽑아서 사용한다. 포인터를 신경쓰지 않고 특정 배열의 요소를 가져다 쓸 수 있는 장점이 있다. 하지만 자료형에 신경써야 한다. 편의를 위해 `Auto`로 쓰기도 하나 명시적이지 않아 헷갈리는 단점도 있다.



```cpp
string str {"Hello!"} ; 
for (char c : str){
	cout << "[" << c << "]" ;
}
cout << '\n' ; 

// [H][e][l][l][o][!]
```



## Array(배열)이란?

**배열(array)** 은 자료형이 같은 여러 개의 값을 연속적으로 저장할 수 있는 데이터 구조이다.

💡 왜 자료형이 같아야 할까? Python의 `list` 는 여러 데이터 형이여도 되는데 말이다!!!

배열에서 각 값은 배열 원소(element)라는 개별 공간에 저장된다. 컴퓨터는 이 모든 원소들을 메모리에 연속적으로 배치한다. 그렇기 때문에 정수 포인터로 "한 칸"의 개념을 정의하기 위해서는 자료형이 필요하다.

배열을 선언하는 구문에서는 다음과 같은 세 가지를 선언한다.

- 각 원소에 저장될 값의 데이터형
- 배열의 이름
- 배열 원소의 개수

```cpp
// type name [elements];
int foo [5];
```

## 배열의 성질

1. O(1)에 k번째 원소를 확인/변경 가능

2. 추가적으로 소모되는 메모리의 양(=Overhead)가 거의 없음

3. **Cache hit rate**가 높음 (메모리 상에 붙어 있기 때문에)

4. 메모리 상에 연속한 구간을 잡아야 해서 할당에 제약이 걸림 (충분한 공간이 있더라도 연속적으로 빈 공간이 없으면 할당이 되지 않음)



[캐시가 동작하는 아주 구체적인 원리](https://parksb.github.io/article/29.html)



### Principle of Locality

'자주 사용하는 데이터’에 관한 판단은 지역성의 원리를 따르며, 지역성 원리는 시간 지역성(Temporal locality)과 공간 지역성(Spatial locality)으로 구분해서 볼 수 있다.



![img](https://user-images.githubusercontent.com/6410412/54877425-e73f7280-4e61-11e9-9526-d33a04c189f3.png)



**Cache Metrics** 

캐시의 성능을 측정할 때는 히트 레이턴시(Hit latency)와 미스 레이턴시(Miss latency)가 중요한 요인으로 꼽힌다.

CPU에서 요청한 데이터가 캐시에 존재하는 경우를 캐시 히트(Hit)라고 한다. 히트 레이턴시는 히트가 발생해 캐싱된 데이터를 가져올 때 소요되는 시간을 의미한다. 반면 요청한 데이터가 캐시에 존재하지 않는 경우를 캐시 미스(Miss)라고 하며, 미스 레이턴시는 미스가 발생해 상위 캐시에서 데이터를 가져오거나(L1 캐시에 데이터가 없어서 L2 캐시에서 데이터를 찾는 경우) 메모리에서 데이터를 가져올 때 소요되는 시간을 말한다.

평균 접근 시간(Average access time)은 다음과 같이 구한다:

`Average access time = Hit latency + Miss rate × Miss latency`

캐시의 성능을 높이기 위해서는 캐시의 크기를 줄여 히트 레이턴시를 줄이거나, 캐시의 크기를 늘려 미스 비율을 줄이거나, 더 빠른 캐시를 이용해 레이턴시를 줄이는 방법이 있다.





## 포인터 연산 (주소값 연산)

**증감 연산자**: 1을 증가시키는 연산자. `a++`  `++a`

증감 연산자는 포인터 변수에 대해서도 적용 가능하다! → **p++/p-- 와 같은 연산이 가능**하다는 뜻이다!

그런데 같은 연산자이지만 똑같이 1씩 증감을 시키지 않는다! (연산자 오버로딩)

예를 들어, int형 원소들로 이루어진 배열 `arr`와, int형 변수를 가리키는 int*형 포인터 `p`가 있다고 하자.

`p`는 `arr`의 첫 번째 원소 `arr[0]`을 가리키고 있다. (`p = arr;` 혹은 `p = &arr[0]`)

이 때 `p++;` 혹은 `p = p + 1` 연산을 실행하면 **p의 원래 주소값에 16진수로 4만큼 증가**하여 다음 원소`arr[1]`를 가리키게 된다.

- **왜 4만큼 증감하는가?**

**int는 4byte크기의 데이터 타입**이기 때문!!!

**메모리 상에서 변수가 차지하는 방 한 칸의 크기가 4**이기 때문이다. 따라서 **실제 16진수로 이루어진 주소값은 4만큼 증가**했을지라도, **배열에서는 그 다음(+1) 원소인 `arr[1]`을 가리키는 것**이다!

→ 여기서 우리는 `arr[0]`와 `arr[1]`이 배열 상에서는 1칸 거리를 가지지만, **메모리 공간 상에서는 4칸(즉, 4byte)만큼의 거리를 가지고 있다는 사실**을 알 수 있다. (double이면 8byte! char이면 1byte!)





## 배열의 INSERT, DELETE

```cpp
#include <iostream>
using namespace std;

void insert(int idx, int num, int arr[], int& len){
    for (int i = len; i > idx; i--) {
        arr[i] = arr[i-1];
    }
    arr[idx] = num;
    len++;
}

void erase(int idx, int arr[], int& len){
    len--;
    for (int i = idx; i < len; i++) {
        arr[i] = arr[i+1];
    }
}

void printArr(int arr[], int& len){
  for(int i = 0; i < len; i++) cout << arr[i] << ' ';
  cout << "\n\n";
}

void insert_test(){
  cout << "***** insert_test *****\n";
  int arr[10] = {10, 20, 30};
  int len = 3;
  insert(3, 40, arr, len); // 10 20 30 40
  printArr(arr, len);
  insert(1, 50, arr, len); // 10 50 20 30 40
  printArr(arr, len);
  insert(0, 15, arr, len); // 15 10 50 20 30 40
  printArr(arr, len);
}

void erase_test(){
  cout << "***** erase_test *****\n";
  int arr[10] = {10, 50, 40, 30, 70, 20};
  int len = 6;
  erase(4, arr, len); // 10 50 40 30 20
  printArr(arr, len);
  erase(1, arr, len); // 10 40 30 20
  printArr(arr, len);
  erase(3, arr, len); // 10 40 30
  printArr(arr, len);
}

int main(void) {
  insert_test();
  erase_test();
}
```



## STL vector

*배열은 크기가 고정이고 vector는 크기가 동적으로 변한다*

[참고 문서](https://cplusplus.com/reference/vector/vector/)

```cpp
#include <vector>
using namespace std;

int main(void) {
  vector<int> v1(3, 5); // {5,5,5};
  cout << v1.size() << '\n'; // 3
  v1.push_back(7); // {5,5,5,7};

  vector<int> v2(2); // {0,0};
  v2.insert(v2.begin()+1, 3); // {0,3,0};

  vector<int> v3 = {1,2,3,4}; // {1,2,3,4}
  v3.erase(v3.begin()+2); // {1,2,4};

  vector<int> v4; // {}
  v4 = v3; // {1,2,4}
  cout << v4[0] << v4[1] << v4[2] << '\n';
  v4.pop_back(); // {1,2}
  v4.clear(); // {}
}
```


# Week3

## Linked List(연결리스트)란?

**Linked List(연결리스트)** 는 원소들을 저장할 때 그 다음 원소가 있는 위치를 포함시키는 방식으로 데이터를 저장하는 자료구조이다.

`정석적인 구현`
:  NODE 구조체나 클래스를 만들어서 원소가 생성될 때 동적할당

```cpp
struct Node {
   struct Node *prev, *next;
   int data;
};
```
💡 *STL list가 Doubly Linked List 구조를 가지고 있기 때문에 코테에서는 그냥 STL 가져다 쓰기!*

## 연결리스트의 성질

- k번째 원소를 찾기 위해 O(k)의 시간이 필요하다.
- 임의의 위치에 원소를 추가하거나 임의 위치의 원소 제거가 O(1) 이다.
- 메모리 상에 데이터들이 연속해있지 않으니까 Cache hit rate가 낮지만 할당이 쉽다.

### 연결리스트 vs. 배열

||연결리스트|배열|
|:---:|:---:|:---:|
|k번째 원소의 접근|O(1)|O(k)|
|임의 위치에 원소 추가/제거|O(N)|O(1)|
|메모리 상의 배치|연속|불연속|
|추가적으로 필요한 공간</br>(Overhead)|-|O(N)|

**데이터 접근이 주 업무일 경우 → 배열**  
**데이터 수정이 주 업무일 경우 → 연결리스트**

## STL List

[참고 문서](https://www.cplusplus.com/reference/list/list/)

[관련함수 정리](https://losskatsu.github.io/programming/c-stl-list/#1-%EA%B4%80%EB%A0%A8-%ED%95%A8%EC%88%98-%EC%A0%95%EB%A6%AC)

### iterator

집합에서 요소 하나하나를 읽어오는 방법

- begin : 집합의 첫 번째 요소의 주소 반환
- end : ****집합의 마지막 번째 다음 요소의 주소**** 반환

![image](https://user-images.githubusercontent.com/86343047/164389984-f95bd191-38ab-4a60-81d1-18ae543fd3b2.png)


### 예시
```cpp
int main() 
{ 
    // 리스트 생성 
    list<int> a;  
 
    // 원소 추가 
    a.push_back(22); 
    a.push_back(33); 
    a.push_front(11); 
    a.push_back(44); 
    a.push_back(55); 
  
    // 반복자 생성 
    list<int>::iterator iter = a.begin(); 
 
    // 리스트 출력 
    for(iter=a.begin(); iter!=a.end(); iter++) 
    { 
        cout << *iter << endl; // 원본 리스트: 11 22 33 44 55 
    } 
 
    cout << "" << endl; 
    cout << "" << endl; 
  
    // 원소 삭제 
    a.pop_front(); 
    a.pop_back(); 
     
    for(iter=a.begin(); iter!=a.end(); iter++) 
    { 
        cout << *iter << endl; // 원소 삭제후 리스트: 22 33 44 
    } 
  
    cout << "" << endl; 
    
    // 리스트 사이즈 출력 
    cout << a.size() << endl; // 3 출력( 22, 33, 44 이므로) 
  
    // 리스트가 비어있는가 
    cout << a.empty() << endl; // 비어있지 않으므로 0 반환 
      
    // 리스트 첫번째 원소 출력 
    cout << a.front() << endl; // 22 
  
    // 리스트 마지막 원소 출력 
    cout << a.back() << endl; // 44 
  
    cout << "" << endl; 
 
    // 반복자 2번째 위치로 이동 
    iter++; // 반복자가 두번째 원소(33)를 가리킴 
    iter++; // 반복자가 세번째 원소(44)를 가리킴 
    a.insert(iter, 55555); 
    for(iter=a.begin(); iter!=a.end(); iter++)  // for(auto i : a) cout << i << ' '; 도 사용가능
    { 
        cout << *iter << endl; //세번째 원소(44) 전에 추가하는 것(22,55555,33,44) 
    }  
}
```

# Week4 

## Stack 
- Last in First out (LIFO) 방식으로 원소를 저장하며 입출력하는 자료구조
![image](https://user-images.githubusercontent.com/97454766/166864875-d6254d7a-62d8-49eb-8661-d271ee6de87e.png)


## Stack의 성질
- 원소의 추가 = O(1)   
- 원소의 제거 = O(1) 
- 최상단 원소의 확인 = O(1)
- 최상단 원소가 아닌 원소들의 확인과 변경은 원칙적으로는 불가능
(추가,제거, 원소 확인되는 위치가 `top`으로 고정됨)


## STL Stack
```
#include <stack>     // stack library
#include <iostream>
using namespace std;

int main(){
stack<int> S1;      // stack<자료형> 스택명  형식으로 선언, 
stack<int> S2;
stack<int> S3[10];  // "stack"을 담는 array 선언 가능 : 
                    // S3[0], S3[1], ... 은 각각의 서로 다른 Stack

S1.push(10);        // [10]         , `top` : 10
S1.push(20);        // [10, 20]     , `top` : 20  (10 현재 접근 불가)
S1.push(30);        // [10, 20, 30] , `top` : 30  (10, 20 현재 접근 불가)

S1.pop();           // [10, 20]   , 최상단 element 30이 내보냄 
// cout << S1.pop();    // error : python과 달리, c++의 pop은 return이 없음
cout << S1.top();   // [10, 20]   , 최상단 element인 20 출력

S1.empty();         // 스택이 비었을 경우 true , 아닐 경우 false 반환

cout << S1.size();          // 스택의 사이즈 return

S1.swap(S2);         // 서로 다른 두 스택의 element를 바꾸는 function
//S1.clear;          // 스택은 clear 함수를 지원하지 않는다.

}
```

## array를 이용한 구현 

#### 1) Stack class+function 구현
```
#include <iostream>
using namespace std;

class Stack{
// member variables
private:
    int stack_size;
    int num_elem;
    int* stack_bottom;
    int* stack_top;
    int* cur_ptr;
// member functions &constructor
public:
    Stack();
    Stack(int, int*);
    void push(int);
    void pop();
    int size();
    bool empty();
    int top();

    static void test_stack();
};

Stack::Stack(){   // 기본 사이즈는 10
    int *arr = new int[10]; 
    stack_size  = 10;
    stack_bottom = arr+stack_size-1;  // 첫번째 : bottom
    stack_top = arr;   // 마지막 : top 
    cur_ptr = stack_bottom; // 처음에는 bottom pointing
    num_elem = 0;
}

Stack::Stack(int s, int* arr){
    stack_size = s;
    stack_bottom = arr+s-1;  // 첫번째 : bottom
    stack_top = arr;   // 마지막 : top 
    cur_ptr = stack_bottom; // 처음에는 bottom pointing
    num_elem = 0;
}
void Stack::push(int val){
    if(cur_ptr==stack_top) return;
    *(cur_ptr-1) = val;
    cur_ptr = cur_ptr-1;// 하나 들어오면 포인터도 위로 한칸
    num_elem ++;   // 
}
void Stack::pop(){
    if(cur_ptr == stack_bottom){
        std::cout << -1;
        return; 
    }
    *(cur_ptr) = 0;
    cur_ptr++; // 하나 빠지면 포인터 밑으로 한칸 
    num_elem --;
}
int Stack::size(){
    return num_elem;
}
bool Stack::empty(){
    if(cur_ptr == stack_bottom){
        return true;
    }
    return false;
}
int Stack::top(){
    if(cur_ptr == stack_bottom){
        return -1;
    }
    return *(cur_ptr);
}

void Stack::test_stack(){
    Stack s;
    s.push(10);
    s.push(20);
    s.push(30);
    s.pop();
    cout << s.top() << endl;
    cout << s.top() <<endl;
    cout << s.top() << endl;
    cout << s.empty()<<endl;
}


int main(){
    Stack::test_stack();
}
```

#### 2) Stack function만 구현하기 (인터넷 자료 참고)
url : [[Algorithm][Stack] 스택 개념 및 구현](https://aronglife.tistory.com/entry/AlgorithmStack-%EC%8A%A4%ED%83%9D-%EA%B0%9C%EB%85%90-%EB%B0%8F-%EA%B5%AC%ED%98%84)
```
#include <stdio.h>
#include <iostream>
 
int MAXLEN = 10;
int S[MAXLEN]; // 길이는 사용자 설정.
int curidx{-1};
 
// push함수
void Spush(int data){
    curidx++;
    
	if(curidx == MAXLEN) {
    	printf("Exceed stack size\n");
        return;
    }
    else    S[curidx] = data;
}
 
// pop 함수
void Spop(){
    if( curidx == -1){
        printf("No data in stack\n");
        return;
    }
    else    curidx--;
}
 
// top함수
int Stop(){
    if(curidx == -1){
        printf("No data in stack\n");
        return -1;
    }
    else return S[curidx];
}
 
// size() 함수
int Ssize(){
    return curidx+1;
}
 
// empty()함수
int isSempty(){
    if (!(curidx+1)) return 1;
    else return 0;
}
```

# Week6

## BOJ_11003: 최솟값 찾기

- 아이디어는 덱을 정렬된 상태(오름차순)로 유지하고, 덱의 최댓값을 현재 num으로 유지하는 것. 범위 안의 최솟값만 알면 되기 때문에, num보다 큰 값은 유지할 필요가 없다.
- num이 들어오면 
- 1) dq.back을 보면서 num보다 크면 다 pop -> 오름차순으로 정렬됨
  2) num을 push
  3) front를 본다. front는 제일 작은 수. 이제 range 조건에 맞는지를 체크.

```c++
for (int i = 0; i < n; ++i) {
  int num;
  cin >> num;
  
  // 1)
  while (!dq.empty() && dq.back().second >= num) {
    dq.pop_back();
  }

  // 2)
  dq.push_back({i, num});

  // 3)
  if (dq.front().first <= i - m) {
    dq.pop_front();
  }

  cout << dq.front().second << " ";
}
```

- 같은 맥락으로 우선순위큐를 사용해도 해결 가능하다. 단, 메모리를 더 많이 잡아먹고, push마다 정렬을 하기 때문에 속도도 더 느리다.

## BOJ_1021 회전하는 큐

- 아이디어는 덱의 사이즈 / 2를 index와 비교하는 것. 그렇게 하면 2번 연산이 필요한지 3번 연산이 필요한지 판단할 수 있다.

## BOJ_4949 균형잡힌 세상

- STL Stack 사용 시 조심해야 하는 부분: top, pop은 empty면 runtime error!
- top, pop 연산을 하기 전에 empty 체크를 꼭 해야 한다.

```c++
if (stk.top() != '(') return false; // runtime error 발생 가능
if (stk.empty() || stk.top() != '(') return false; // top 전에 empty 체크. empty면 뒤 안 봄
```

## BOJ_2504 괄호의 값

- 괄호를 체크하면서 값도 함께 저장
- 더해질 값을 tmp로 두고 stack에 괄호가 push/pop될 때마다 괄호의 종류에 맞게 2 또는 3을 곱하거나 나눈다.

