## 학습목표
- 자바와 왜 연동해야 하는가?
- SQL문장 익숙해지기

# Run SQL Command Line
- ```conn``` : 사용자 계정에 접근
```
SQL> conn hr/happy
Connected.
```
- ```엔터``` : 저장
- ```ed``` _파일명_ : 편집기 열기
- ```DESC``` _table명_ : 컬럼명 확인
- ```FROM DUAL``` : 원본데이터 없이 연습할 때
```
SQL> DESC emp;
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO                                     NOT NULL NUMBER(4)
 ENAME                                              VARCHAR2(10)
 JOB                                                VARCHAR2(9)
 MGR                                                NUMBER(4)
 HIREDATE                                           DATE
 SAL                                                NUMBER(7,2)
 COMM                                               NUMBER(7,2)
 DEPTNO                                             NUMBER(2)
```
- ```DESC``` dept : 구조 확인
```
SQL> DESC dept
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                             NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)
```
- ```@``` _파일명_ : 편집기파일 안에 있는 코드 수행
  - 관리자권한으로 실행하지 않으면 다른 곳에 저장됨
  - 관리자권한으로 실행하면 [oraclexe-product- server - bin]에 저장됨
- ```set linesize``` _숫자_ : 너비 조절
- ```set pagesize``` _숫자_ : 한페이지에 숫자만큼 row가 배치되도록 설정(디폴트 : 14줄이 1페이지임)

# 오라클의 단점
- 오류가 나도 다음문장을 실행함(비절차적언어)
- 자바 : 오류가 나면 중간에 종료함

# 오라클 주의점
- 오라클은 정렬이 안된 상태임 => 오라클은 저장된 순서로 읽어오기 때문에
- 오라클은 대소문자를 구분하지 않음
- 날짜, 문자는 작은 따옴표(' ') 안에 작성해야 함
  - 숫자는 작은따옴표(' ')를 사용하지 않음

# 오라클의 데이터형
```
// 오라클 데이터형
SQL> DESC dept
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                             NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)
```

``` java
// 자바로 변형
class DeptVO
{
    int deptno;
    String dname;
     String loc;   
}

```


### 문자형
> 자바 : String

|유형| 오라클|자바|
|---|------|------|
|고정|     CHAR     | List | 
|가변|VARCHAR , CLOB| ArrayList|


- CHAR(1~2000byte)
  - 한글은 2byte(자음+모음)이기 때문에 ```CHAR(4)```는 한글 두글자만 저장 가능
  - 고정형이기 때문에 지정해둔 만큼 메모리크기를 무조건 할당함
  - 글자수가 일정할 때 주로 사용
- VARCHAR2(1~4000byte)
  - 가변형이기 때문에 들어온 갯수만큼 메모리 지정해줌
  - 가장 많이 쓰이는 데이터형
- CLOB(~4GB)
  - 많은 양의 데이터 저장이 가능하기 때문에 줄거리, 뉴스, 자기소개 등에 쓰이는 데이터형임
  - 가변형이기 때문에 들어온 갯수만큼 메모리 지정해줌

### 숫자형
> 자바 : int, double
- NUMBER(4) 
  - 정수형
  - 38자리까지 저장 가능함
- NUMBER(7,2) 
  - 정수 OR 실수형
  - ( ) 안 뒤에 숫자는 소수점 자리수 

### 날짜형
> 자바 : java.util.Date
- DATE
- TIMESTAMP
  - 운동 경기할때 주로 사용되는 시간단위

### 기타형
> 자바 : java.io.InputStream

- BFILE
  - 4GB까지 저장할수 있음
  - 파일형식으로 저장됨
- BLOB
  - 4GB까지 저장할수 있음
  - 바이트 형식으로 저장됨
  - 증명사진, 동영상, 그림파일에 주로 사용됨

# SQL언어
![](https://media.geeksforgeeks.org/wp-content/uploads/sql-commands.jpg)
### DCL : 데이터 제어 , 접근권한 주고 뺏기(DBA들의 권한)
  - GRANT : 권한 부여
    - (예) GRANT CREATE VIEW TO _hr_ : hr에게 view를 생성할 수 있는 권한을 주겠다
  - REVOKE : 권한 해제
### DML : 데이터 조작어
  - SELECT : 데이터 검색 (DQL : 질의어)
  - INSERT : 데이터 추가
  - UPDATE : 데이터 수정
  - DELETE : 데이터 삭제(ROW 한줄씩)
### DDL : 데이터 정의어
  - DBA : table, view, sequence, PL/SQL
  - CREATE : 생성
  - DROP : 삭제(파일 삭제)
  - ALTER : 수정
  - RENAME : 이름변경
  - TRUNCATE : 잘라내기(파일 유지)
### TCL : 트랜잭션 제어(일괄처리)
  - COMMIT : 정상수행
  - ROLLBACK : 취소(*이미 저장되면 취소 못함)


# SQL문 작성 방법
- 대소문자 구분X
  - 저장된 데이터는 대소문자를 구분하지만 명령어는 대소문자 구분하지 않음
  * 일반적으로 키워드는 대문자로 입력함
  * 다른 모든 언어, 테이블이름, 열이름은 소문자로 입력(권장)
```
SELECT ename FROM emp WHERE ename LIKE '%A%';
SELECT ename FROM emp WHERE ename LIKE '%a%';
```
- 여러 줄에 입력할 수 있음
- 마지막 절의 끝에 ';'을 통해 명령이 끝났음을 표시함


# DML : 데이터 조작어
- SELECT : 데이터 검색
- INSERT : 데이터 추가
- UPDATE : 데이터 수정
- DELETE : 데이터 삭제(ROW단위)


# SELECT
> 데이터베이스로부터 저장되어 있는 데이터를 검색하는데 사용됨
SELECT 전체검색 or 원하는 데이터만 검색
FROM table명(데이터가 저장된 위치)
[
    1. WHERE (조건) : 일반 사용자가 요청한 데이터 검색
    2. GROUP BY : 지정된 그룹별로 데이터 처리
       HAVING : 그룹별 조건
    3. ORDER BY : 정렬
       (ASC : 올림차순 / DESC : 내림차순)
]


## 필수조건
```
SELECT() FROM (table명 , view명 , SELECT~~)
```
- SELECT 뒤 ( )부분에 들어갈 내용
  - 필요한 데이터만 가져올때 : ```컬럼명1, 컬럼명2, 컬럼명3...```
  - 전체 데이터를 가져올때 : ```*```
  - SELECT는 자바에서의 for문의 기능을 한다고 볼 수 있음

- FROM 뒤에 들어갈 수 있는 내용
  - table명 , view명 , SELECT~~

### 전체 가져오기

```
select * from emp;
```

### 원하는 컬럼만 가져오기

```
SELECT empno, ename, hiredate, job,sal FROM emp;
```
  - || : 문자열 결합
  - 작은따옴표(' ') : 문자열 처리

```
SQL> SELECT ename ||'님의 이번달 급여는 '||sal||'입니다' FROM emp;

ENAME||'님의이번달급여는'||SAL||'입니다'
-----------------------------------------
SMITH님의 이번달 급여는 800입니다
ALLEN님의 이번달 급여는 1600입니다
```
  - 큰따옴표(" ") : 별칭주기
  
```
SQL> SELECT empno "사번", ename "이름", hiredate "입사일", sal "급여",comm as 성과급 FROM emp;
```





## 옵션조건
```
WHERE 조건(if) 
GROUP BY 그룹컬럼
HAVING 그룹 조건
ORDER BY 컬럼명(ASC|DESC)
```
  - 옵션들의 순서 틀리면 오류발생

### WHERE : 조건검색(자바의 if조건문과 같은 용도)
- ```WHERE``` _컬럼명_ _연산자_ _값_
```
-- 80년도에 입사한 사람 찾기
SQL> select ename, sal,hiredate from emp where hiredate>='80/01/01' and hiredate<='80/12/31';

-- 이름중에 KING이 들어간 사람
WHERE ename='KING';

-- 이름중에 알파벳순서가 K보다 뒤인 사람 찾기
WHERE ename>'KING';

-- 이름중에 알파벳순서가 K보다 앞인 사람 찾기
WHERE ename<'KING';
````
    - 날짜, 문자는 작은 따옴표(' ') 안에 작성해야 함
    - 숫자는 작은따옴표(' ')를 사용하지 않음
    - 값은 대소문자를 구분한다.(명령어는 구분X)

#### WHERE문장을 사용하기 위해서 반드시 필요한 연산자

- ```산술연산자``` : + , - , * , /
  - ```/```
    - 0으로 나눌 경우에 오류 발생함
    - 무조건 결과값이 실수로 나온다(5/2=2.5)
```
SQL> SELECT ename "이름", sal "급여" , sal*12 "연봉" FROM emp;

이름                       급여       연봉
-------------------- ---------- ----------
SMITH                       800       9600
ALLEN                      1600      19200
```

- ```비교연산자```
  - ```=``` : 같다
  - ```!=``` , ```<>``` , ```^=``` : 같지 않다.
  - ```<``` : 작다
  - ```>``` : 크다
  - ```<=``` : 작거나 같다
  - ```>=``` : 크거나 같다
  - 오라클에서는 비교연산자로 문자열이나 날짜를 비교할 수 있다.(자바에서는 equals(),compare()를 사용하지 않으면 불가능)

- ```논리연산자``` : 두 개의 조건을 비교할 때 사용함
  - 자바에서는 ```&&``` , ```||```의 역할
  - 오라클에서 ```&```는 Scanner , ```||```는 문자열 결합 역할을 담당함
  - OR : 둘 중에 한 개가 true면 true
  - AND : 둘 다 true이면 true

- ```NULL``` : 아예 값이 없는 것
  - 오라클에서 null과 연산하면 null값이 나온다(10+null=null)
  - NULL값일 경우에 처리하는 연산자 : ```IS NULL```
  - NULL값이 아닐 경우에 처리하는 연산자 : ```IS NOT NULL```

- ```IN``` : OR가 여러개일 경우에 대체하는 연산자
```
SQL> deptno=10 OR deptno=20 OR deptno=30;
SQL> IN(10,20,30);
```


- ```BETWEEN ~ AND``` : 기간이나 범위를 구할 때 사용
  - 기간 , 범위
```
// JAVA
sal>=100 && sal<=3000
// ORACLE
sal BETWEEN 100 AND 3000
```



- ```LIKE``` : 유사문자열 찾기
  - % : 문자열 
  - _ : 한개문자

```
'A%'    // A로 시작하는 모든 문자열 (자바 : startsWith()와 유사)
'%A'    // A로 끝나는 모든 문자열   (자바 : endsWith()와 유사)
'%A%'   // A를 포함하고 있는 모든 문자열 (자바 : contains()와 유사)
'_A'    // A로 끝난 2글자의 문자열
'__C__' // 가운데 C가 들어간 5글자의 문자열


### GROUP BY
- ```GROUP BY``` : 그룹별 처리

### WHERE
- ```HAVING``` : 그룹 조건
  - GROUP BY가 쓰이지 않았다면 존재할 수 없음

### WHERE
- ```ORDER BY``` : 정렬
  - 속도가 느려서 주로 INDEX사용
  - DESC : 내림차순
  - ASC : 오름차순(생략가능)
  - 오라클은 1번부터 시작됨

```
SQL> SELECT ename,sal FROM emp ORDER BY sal; // ORDER BY 뒤에 sal 대신 2로 입력해도 됨(ename은 1)

ENAME                       SAL
-------------------- ----------
SMITH                       800
JAMES                       950
ADAMS                      1100
```





## 기타
- ```DISTINCT``` : 중복된 데이터를 제외하고 출력
```
SQL> SELECT DISTINCT job FROM emp;
SQL> SELECT DISTINCT deptno FROM emp;
```
- ```&``` : 입력하시오
```
SQL> SELECT ename FROM emp WHERE empno=&no;
Enter value for no: 7788
old   1: SELECT ename FROM emp WHERE empno=&no
new   1: SELECT ename FROM emp WHERE empno=7788

ENAME
--------------------
SCOTT
```
- ```AND``` : 자바에서의 & 기능
- ```LIKE``` : 자바에서의 contains
- ```--``` : 한줄 주석
- ```/* */``` : 여러줄 주석

## 예시
> 검색어 입력받아서 해당 문자열 포함하는 데이터 찾기
```JAVA
// 검색어 입력 받기
Scanner scan = new Scanner(System.in);
System.out.println("검색어 입력 : ");
String data = scan.next();

// SQL문장 전송
String sql="SELECT ename FROM emp WHERE ename LIKE '%'||?||'%'";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setString(1, data);
```
