# 내용정리 
## 코드 1
```c
#include <stdio.h>
void PrintData(int k)
{
  printf("data : %d\n", k); // 정수형 매개변수 k를 받아서 data : k값 형태로 출력
}
int main()
{
  int n = 10;

  PrintData(n);
  PrintData(n); //PritnData(n)을 두번 호출하여 값은 값을 두번 출력함
}
```

### 결과 
```c
data: 10 
data: 10
```

## 코드 2
```c
#include <stdio.h>
void PrintData(int* p) // PrintData함수-> 포인터 int* p를 매개변수로 받음 , * p는 p가 가리키는 주소의 값을 의미함
{
  printf("data : %d\n", *p);
}
int main()
{
  int n = 10; // 정수형 변수 n을 선언하고 10을 저장함

  PrintData(&n); // PrintData(&n)은 변수 n의 주소를 함수에 전달함
  PrintData(&n); // 함수 안에서는 이 주소를 이용하여 변수 n의 값을 출력함
}
```

### 결과 
```c
data: 10 
data: 10 
```

### 🔥앞에 코드 1과 코드 2의 차이점 
- 코드 1 : 값을 직접 넘김, PrintData(n)
- 코드 2 : 주소를 넘기고 그 주소에서 값을 가져옴 


## 코드 3
```c
#include <stdio.h>
void PrintData(int* p)
{
  printf("data : %d\n", *p); // *p는 포인터p가 가리키는 메모리 주소에 있는 값을 의미함. 
}
int main()
{
  int n = 10;  // 정수 변수 n 선언 및 10으로 초기화 
  int* p2 = &n; // n의 주소를 포인터 p2에 저장 
  PrintData(&n); //n의 주소를 PrintData에 전달(직접 넘김)
  PrintData(p2); // 포인터 p2를 PrintData에 전달(이미 주소를 담고 있는 포인터를 넘긴 것) 
}
```

### 결과 
```c
data : 10 
data: 10 
```

## 코드 4
```c
#include <stdio.h>
void PrintData(int* p)
{
  printf("data : %d\n", *p); // 포인터가 가리키는 값 출력 
  *p = 200; // 포인터가 가리키는 값(실제 변수)을 200으로 변경
}
int main() // 원본 변수의 값 자체가 바뀌는 중요한 부분임
{
  int n = 10; // 정수형 변수n에 10을 저장 
  int* p2 = &n; n의 주소를 p2에 저장 
  PrintData(&n); // n의 주소를 전달=> n의 값이 200으로 바뀜
  PrintData(p2); // p2도 n을 가리키고 있으므로 다시 200이 출력됨 
}
```

### 결과 
```c
data: 10 
data: 200
```

### 🔥중요포인트 
- 포인터를 함수에 넘기면 실제 변수 값도 바꿀 수 있음 
- 포인터->'주소'를 다루기 때문에 변수 복사 없이 직접 접근이 가능함

## 코드 5 
```c
#include <stdio.h>
void UpdateData(int n, int data) //n과 data는 이 함수 안에서만 쓰이는 지역 변수 
{
  n = data; // main함수에 있는 n에 영향을 주지 않음 
}
int main()
{
  int n = 10; // n= 10
  printf("data : %d\n", n); // 출력: 10 
  UpdateData(n, 200); //n의 복사본을 넘김 
  printf("data : %d\n", n); 다시 출력: 여전히 10 
}
```

### 결과 
```c
data: 10 
data: 10
```

### 설명 
 값이 그대로인 이유: UpdateData(n, 200)호출 시
-> main 함수의 n의 값이 복사되어 함수로 전달됨 
- 함수 안에서의 이 복사본이 바뀔 뿐, 원래 main의 n에 영향 X


## 코드 6
```c 
#include <stdio.h>
void UpdateData(int* p, int data) //p는 정수를 가리키는 포인터 
{
  *p = data; //p가 가리키는 메모리(즉, 실제 변수)의 값을 data로 바꾸는 것
}
int main() 
{
  int n = 10;

  printf("data : %d\n", n); //출력: 10 
  UpdateData(&n, 200); //n의 주소를 함수에 전달 (&n = 변수 n의 주소) 
  printf("data : %d\n", n); //출력: 200
}
```
### 결과 
```c
data: 10 
data: 200
```

### 설명 
1. UpdateData(n, 200); 
- 값만 복사해서 전달
- 원본 변수 값 바뀌지 않음 

2. UpdtaeData(&n, 200); 
- 주소를 전달해서 원본 직접 수정
- 원본 젼수 값 바뀜 

## 코드 7
```c
#include <stdio.h>
void UpdateData(int* p, int data)
{
  *p = data; // 🔥포인터가 가리키는 값을 data로 바꿈
}
int main()
{
  int n = 10; //n이라는 변수에 10 저장 
  int* k = &n; //k는 n을 가리키는 포인터
  printf("data : %d\n", n); //첫 출력-> 10 
  UpdateData(&n, 50); //🔥n의 값을 50으로 변경 
  UpdateData(&*k, 60); // 🔥*k는 n을 가리키고, &*K는 다시 k가 가리키는 주소이므로 &n과 같음==>>>> k가 가리키는 값을 60으로 변경 
  printf("data : %d\n", *k); // k가 가리키는 값 출력-> 60 
}
```

### 결과 
```c
data: 10
data: 60
```

### 💡 참고 
- &*k는 그냥 k와 같은 표현임

## 코드 8 
포인터를 활용해서 값을 초기화하고 1씩 증가시킨뒤, 그 값을 출력하는 구조
```c
#include <stdio.h>
void ResetData(int* p) //ResetData 함수-> 정수를 가리키는 포인터를 받아서 그 값 자체를 0으로 만듦. 
{
  *p = 0; // 포인터가 가리키는 변수 값을 0으로 초기화 
}
void PrintData(int data)
{
  printf("data : % d\n", data);  // 값을 출력 // %d는 양수에는 공백 , 음수에는 -를 출력하는 형식임
}
void IncrementData(int* p)
{
  *p = *p + 1; // 포인터가 가리키는 값을 1 증가시킴
}
int main()
{
  int n; //정수형 변수 선언(초기값 없음)
  ResetData(&n); // n을 0으로 초기화
  PrintData(n); // 출력: 0
  IncrementData(&n); // n을 1증가 -> n = 1
  PrintData(n); // 출력:1 
}

```

### 결과 
%d 때문에 출력값 앞에 공백이 하나 들어감, 만약 공백 없이 출력하고 싶으면-> %d\n으로 바꾸면 됨 
```c
data: 0
data: 1
```

### 🔥설명
- ResetData(&n) : 변수 n을 0으로 초기화 
- IncrementData : 변수 n값을 1 증가 
- PrintData: 현재 값을 출력 


## 코드 9
```c
#include <stdio.h>
void ResetData(int* p)
{
  *p = 0; //n 값을 0으로 초기화
}
void PrintData(int data)
{
  printf("data : % d\n", data); //출력(양수는 앞에 공백) 
}
void IncrementData(int* p)
{
  *p = *p + 1; //값을 1 증가
}
void SetData(int* p, int data) 
{
  *p = data; // 특정 값으로 설정 
}
int main()
{
  int n;  // n선언( 초기화 아직 안됨)
  ResetData(&n); // n  = 0
  PrintData(n); 출력: 0 
  IncrementData(&n); //n = 1
  PrintData(n); // 출력: 1
  SetData(&n, 100); //n = 100
  PrintData(n); // 출력: 100
  IncrementData(&n); //n = 101
  PrintData(n); // 출력: 101
}
```

### 결과 
```c
data: 0 
data: 1
data: 100
data: 101
```

### 설명 
- ResetData-> 값을 0으로 초기화 
- IncrementData-> 값을 1씩 증가 
- SetData-> 값을 원하는 숫자로 설정 
- 포인터를 통해 실제 변수의 값을 직접 수정하고 있음 
- PrintData는 단순히 값을 출력(포인터 사용 X) 


## 코드 10
```c
#include <stdio.h>
int main()
{
  int n = 10; // n이라는 int형 변수 선언하고 초기화 
  int* p = &n; //p는 n의 주소를 가리키는 포인터임

  *p = 20; //p가 가리키는 주소 (n의 주소)에 20을 저장하는 코드==> n의 값은 20이 됨

  char c = 10; //c는 char형 변수, 초기값: 10 
  char* p2 = &c; // p2는 c의 주소를 가리키는 포인터

  *p2 = 5; //p2가 가리키는 주소에 5를 저장==> c의 값: 5

  double d = 9.99; //d는 double형 변수, 초기값: 9.99 
  double* p3 = &d; //p3은 d의 주소를 가리키는 포인터 

  *p3 = 3.141592; //p3이 가라키는 주소에 3.141592를 저장 ==> d의 값: 3.141592
}
```

### 설명
- 포인터와 변수의 관계 : 포인터는 변수의 주소를 저장하며, 이를 통해 변수의 값을 간접적으로 변경할수 있음 

- 타입에 맞는 포인터 사용 : 각 변수 타입에 맞는 포인터 타입을 사용해야함 

-ex) int변수-> int* 이런 형식으로 

## 코드 11
```c
#include <stdio.h>
int main()
{
  //주소의 연산 : 정수 + 정수 가감산
  int n = 10;  //n이라는 int 형 변수를 선언하고 값 10을 할당함 

  printf("%p %d\n", &n, n); 
  printf("%p %d\n", &n + 1, n + 1); 
  printf("%p %d\n"// &n + 2, n + 2); 
  printf("%p %d\n", &n + 3, n + 3);
}
```


### 결과
```c 
 00000076B90FF764 10
00000076B90FF768 11
00000076B90FF76C 12
00000076B90FF770 13
```

### 설명 
1. printf("%p %d\n", &n, n); 
- &n은 변수 n의 주소 
- n은 변수의 값을 출력
- 첫 번째 출력-> n의 주소, 값 10을 출력 
  
2. printf("%p %d\n", &n + 1, n + 1); 
- &n + 1은 n의 주소에 1을 더한 값
- 포인터 연산에서 주소에 숫자를 더하는 것은 그 타입의 크기만큼 주소를 이동시키는 것 
- n+1은 n의 값에 1을 더한 것-> n + 1 = 11
- 두 번째 출력은 n의 주소에 4바이트를 더한 값과 값 11을 출력 

3. printf("%p %d\n", &n + 2, n + 2);
- &n + 2는 n의 주소에서 8바이트( 2*4바이트)만큼 이동한 주소
- n + 2는 n의 값에 2를 더한 것==> n + 2 =12
- 세 번째 출력은 n의 주소에서 8바이트 이동한 주소와 값 12를 출력 

4. printf("%p %d\n", &n + 3, n + 3);
- &n + 3 은 n의 주소에서 12바이트(3*4)만큼 이동한 주소
- n + 3은 n의 값에 3을 더한 값, 즉, n + 3 = 13
- 네 번째 출력은 n의 주소에서 12바이트 이동한 주소와 값 13을 출력 


## 코드 12 
주소 연산을 포인터와 함께 사용하여 , 포인터 산술을 이해하는 예제 
```c
#include <stdio.h>
int main()
{
  //주소의 연산 : 정수 + 정수 가감산
  int n = 10; // n의 값 : 10
  int* p = &n; //p는 n의 주소를 저장하는 int*형 포인터

  printf("%p %p\n", &n, p); //&n은 n의 주소, p는 n의 주소를 가리키는 포인터[p=&n], n의 주소 두개가 동일하게 출력됨
  printf("%p %p\n", &n + 1, p + 1); // 4바이트만큼 이동한 주소-> 포인터 연산에서는 +1 해당, p+1도 4바이트만큼 이동
  printf("%p %p\n", &n + 2, p + 2); // &n + 2는 n의 주소에서 8바이트만큼 이동 
  printf("%p %p\n", &n - 1, p - 1); // &n - 1은 n의 주소에서 4바이트만큼 뒤로 이동한 주소
}0
```

### 결과
```c
00000024D4F6F8C4 00000024D4F6F8C4
00000024D4F6F8C8 00000024D4F6F8C8
00000024D4F6F8CC 00000024D4F6F8CC
00000024D4F6F8C0 00000024D4F6F8C0
```

## 코드 13
```c
#include <stdio.h>
int main()
{
  //주소의 연산 : 정수 + 정수 가감산
  char n = 10;  // n은 char형 변수 , 값: 10 
  char* p = &n; // p는 n의 주소를 저장하는 포인터

  printf("%p %p\n", &n, p); // &n과 p는 같은 주소
  printf("%p %p\n", &n + 1, p + 1); //&n + 1: n의 주소에서 1바이트 증가한 주소, p +1은 p가 가리키는 주소에서 1바이트 증가한 주소  
  printf("%p %p\n", &n + 2, p + 2); // 둘다 2바이트 증가한 주소 
  printf("%p %p\n", &n - 1, p - 1); // 둘다 1바이트 감소한 주소 
}
```

### 결과
```c
000000E361BAF7F4 000000E361BAF7F4
000000E361BAF7F5 000000E361BAF7F5
000000E361BAF7F6 000000E361BAF7F6
000000E361BAF7F3 000000E361BAF7F3

```

### 설명
- char 타입은 항상 1바이트
- p + 1 또는 &n + 1은 1바이트만큼 주소를 이동하게 됨


## 코드 14
- double은 8바이트형식
```c
#include <stdio.h>
int main()
{
  //주소의 연산 : 정수 + 정수 가감산
  double n = 10;
  double* p = &n;

  printf("%p %p\n", &n, p);
  printf("%p %p\n", &n + 1, p + 1);
  printf("%p %p\n", &n + 2, p + 2);
  printf("%p %p\n", &n - 1, p - 1);
}
```

## 코드 15
```c
#include <stdio.h>
int main()
{
  int n = 10;
  int* p = &n; //p는 int형 변수를 가리키는 포인터, &n은 n의 주소, p는 n의 주소 저장 

  printf("%d %d\n", n, *p); //*p도 n의 값과 같아서 10으로 출력됨
}
```

### 결과 
```c
10 10
```


### 설명 
- n : 변수 자체의 값
- &n: 변수의 주소 
- p: n의 주소를 저장한 포인터 
-*p: p가 가리키는 곳의 값

## 코드 16 
```c
#include <stdio.h> 
int main() 
{ 
  // 배열 
  int a = 10; 
  int b = 20; 
  int arr[2] = {10, 20}; 
 
  printf("%d %d\n", a, b); 
  printf("%d %d\n", arr[0], arr[1]); 
 
} 
```

### 설명 
- a,b 는 각각 10, 20으로 초기화된 일반 int 변수 
- arr는 크기가 2인 int 배열-> arr[0]= 10, arr[1]=20
- printf-> 각각의 변수, 배열 요소 출력 



## 코드 17 
```c
#include <stdio.h>
int main()
{
  int arr[4] = { 10, 20, 30, 40 };

  printf("%d %d %d %d\n",
    arr[0], arr[1], arr[2], arr[3]);
}
```
### 설명 
- arr는 크기가 4인 int 배열 -> 각각 10,20, 30, 40으로 초기화 
-printf로 배의 네 요소를 차례대로 출력 

## 코드 18 
```c
#include <stdio.h> // sizeof 이용-> 배열 요소의 크기와 배열 전체 크기를 출력하는 코드 
int main()
{
  int arr[4] = { 10, 20, 30, 40 };

  printf("size arr[2] : %d\n", sizeof(arr[2])); 
  printf("size array : %d\n", sizeof(arr));
  printf("%d ", arr[0]);
  printf("%d ", arr[1]);
  printf("%d ", arr[2]);
  printf("%d ", arr[3]);
  printf("\n");
}
```

### 설명 
1. sizeof(arr[2])
- (arr[2])-> 배열의 세 번째 요소 
- sizeof(arr[2])는 하나의 바이트 크기를 구함
- int 형은 보통 4바이트임 -> 결과 : 4

2. sizeof -(arr[2])
- arr 전체 배열의 메모리 크기를 구함 
- int 하나가 4바이트 곱하기 4개 요소 -> 16바이트가 됨 
- sizeof(arr)=> 16을 출력 


