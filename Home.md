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

###결과 
```c
data: 10 
data: 10 
```

### 앞에 코드 1과 코드 2의 차이점 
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

### 중요포인트 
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
  *p = data;
}
int main()
{
  int n = 10;
  int* k = &n;

  printf("data : %d\n", n);
  UpdateData(&n, 50);
  UpdateData(&*k, 60);
  printf("data : %d\n", *k);
}
```

### 결과 
```c
data: 10
data: 60
```



