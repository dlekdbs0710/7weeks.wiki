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
  printf("data : %d\n", *p);
}
int main()
{
  int n = 10;
  int* p2 = &n;
  PrintData(&n);
  PrintData(p2);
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
  printf("data : %d\n", *p);
  *p = 200;
}
int main()
{
  int n = 10;
  int* p2 = &n;
  PrintData(&n);
  PrintData(p2);
}
```

### 결과 
```c
data: 10 
data: 200
```

## 코드 5 
```c
#include <stdio.h>
void UpdateData(int n, int data)
{
  n = data;
}
int main()
{
  int n = 10;

  printf("data : %d\n", n);
  UpdateData(n, 200);
  printf("data : %d\n", n);
}
```

### 결과 
```c
data: 10 
data: 10
```

## 코드 6
```c 
#include <stdio.h>
void UpdateData(int* p, int data)
{
  *p = data;
}
int main()
{
  int n = 10;

  printf("data : %d\n", n);
  UpdateData(&n, 200);
  printf("data : %d\n", n);
}
```
### 결과 
```c
data: 10 
data: 200
```

## 코드 7


