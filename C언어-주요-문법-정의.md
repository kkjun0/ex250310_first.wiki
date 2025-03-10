### 1. **기본 문법 (Basic Syntax)**

- **프로그램 구조:**  
  ```c
  #include <stdio.h>   // 헤더 파일 포함

  int main() {         // main 함수
      printf("Hello, World!\n");  // 출력
      return 0;        // 프로그램 종료
  }
  ```
- **세미콜론 `;`:** 명령문의 끝에 반드시 사용.  
- **중괄호 `{ }`:** 코드 블록을 나타냄.  

---

### 2. **주석 (Comments)**
- **한 줄 주석:** `// 주석 내용`  
- **여러 줄 주석:**  
  ```c
  /* 
     여러 줄 주석 
  */
  ```

---

### 3. **자료형 (Data Types)**
- **기본형:** `int`, `float`, `double`, `char`  
- **확장형:** `short`, `long`, `unsigned`  
- **크기 확인:** `sizeof(int)`  

---

### 4. **변수 선언과 초기화 (Variables)**
- **선언:** `int a;`  
- **초기화:** `int a = 10;`  

---

### 5. **입출력 (I/O)**
- **입력:**  
  ```c
  int a;
  scanf("%d", &a);   // &는 주소 연산자
  ```
- **출력:**  
  ```c
  printf("Value: %d\n", a);
  ```

---

### 6. **연산자 (Operators)**
- **산술 연산자:** `+`, `-`, `*`, `/`, `%`  
- **대입 연산자:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`  
- **비교 연산자:** `==`, `!=`, `<`, `>`, `<=`, `>=`  
- **논리 연산자:** `&&` (AND), `||` (OR), `!` (NOT)  
- **증감 연산자:** `++`, `--`  

---

### 7. **조건문 (Conditional Statements)**
- **if문:**  
  ```c
  if (a > 0) {
      printf("양수입니다.");
  }
  ```
- **else if / else:**  
  ```c
  if (a > 0) {
      printf("양수");
  } else if (a < 0) {
      printf("음수");
  } else {
      printf("0입니다.");
  }
  ```
- **switch문:**  
  ```c
  switch (a) {
      case 1:
          printf("One");
          break;
      case 2:
          printf("Two");
          break;
      default:
          printf("Other");
  }
  ```

---

### 8. **반복문 (Loops)**
- **for문:**  
  ```c
  for (int i = 0; i < 5; i++) {
      printf("%d ", i);
  }
  ```
- **while문:**  
  ```c
  int i = 0;
  while (i < 5) {
      printf("%d ", i);
      i++;
  }
  ```
- **do-while문:**  
  ```c
  int i = 0;
  do {
      printf("%d ", i);
      i++;
  } while (i < 5);
  ```

---

### 9. **배열 (Arrays)**
- **정의와 초기화:**  
  ```c
  int arr[5] = {1, 2, 3, 4, 5};
  ```
- **접근:** `arr[0]`, `arr[1]` 등.  

---

### 10. **포인터 (Pointers)**
- **선언:** `int *p;`  
- **사용:**  
  ```c
  int a = 10;
  int *p = &a;    // 주소 저장
  printf("%d", *p);  // 값 참조
  ```

---

### 11. **함수 (Functions)**
- **선언:** `int add(int a, int b);`  
- **정의:**  
  ```c
  int add(int a, int b) {
      return a + b;
  }
  ```
- **호출:** `int result = add(3, 4);`  

---

### 12. **구조체 (Structures)**
- **정의:**  
  ```c
  struct Student {
      char name[20];
      int age;
  };
  ```
- **사용:**  
  ```c
  struct Student s1 = {"Alice", 20};
  printf("%s", s1.name);
  ```

---

### 13. **동적 메모리 할당 (Dynamic Memory Allocation)**
- **`malloc` 사용:**  
  ```c
  int *p = (int*)malloc(sizeof(int) * 5);
  if (p != NULL) {
      p[0] = 10;
      free(p);  // 메모리 해제
  }
  ```

---

### 14. **파일 입출력 (File I/O)**
- **파일 열기:**  
  ```c
  FILE *fp = fopen("data.txt", "r");
  ```
- **읽기/쓰기:** `fscanf`, `fprintf`  
- **파일 닫기:** `fclose(fp);`  

---

### 15. **전처리기 (Preprocessor)**
- **매크로:** `#define PI 3.14`  
- **조건부 컴파일:**  
  ```c
  #ifdef DEBUG
      printf("Debug Mode");
  #endif
  ```

---

### 16. **비트 연산자 (Bitwise Operators)**
- `&` (AND), `|` (OR), `^` (XOR), `~` (NOT), `<<` (왼쪽 시프트), `>>` (오른쪽 시프트)  

---

### 요약 📝  
C 언어는 절차지향적인 프로그래밍 언어로, 메모리와 하드웨어에 가까운 작업이 가능! 포인터, 구조체, 메모리 할당 같은 문법이 중요하고, 효율적인 코드 작성을 위해 다양한 연산자와 제어문을 지원.