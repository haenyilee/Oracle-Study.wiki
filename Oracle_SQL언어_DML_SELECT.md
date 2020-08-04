## 학습목표
- 자바와 왜 연동해야 하는가?
- sql문장 익숙해지기

# Run SQL Command Line
- conn : 사용자 계정에 접근
```
SQL> conn hr/happy
Connected.
```
- 엔터 : 저장
- ed 파일명 : 편집기 열기
- DESC table명 : 컬럼명 확인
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
- DESC DEPT : 구조 확인
```
SQL> DESC dept
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                             NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)
```
- @편집기파일명 : 편집기파일 안에 있는 코드 수행
  - 관리자권한으로 실행하지 않으면 다른 곳에 저장됨
  - 관리자권한으로 실행하면 [oracleexe-product- server - bin]에 저장됨
- set linesize 숫자 : 너비 조절
- set pagesize 숫자 : 한페이지에 숫자만큼 row가 배치되도록 설정(디폴트 : 14줄이 1페이지임)

# 오라클의 단점
- 오류가 나도 다음문장을 실행함(비절차적언어)
- 자바 : 오류가 나면 중간에 종료함

# SQL언어
![](https://media.geeksforgeeks.org/wp-content/uploads/sql-commands.jpg)
- DCL : 데이터 제어 , 접근권한 주고 뺏기(DBA들의 권한)
  - GRANT : 권한 부여
    - (예) GRANT CREATE VIEW TO hr : hr에게 view를 생성할 수 있는 권한을 주겠다
  - REVOKE : 권한 해제
- DML : 데이터 조작어
  - SELECT : 데이터 검색 (DQL : 질의어)
  - INSERT : 데이터 추가
  - UPDATE : 데이터 수정
  - DELETE : 데이터 삭제(ROW 한줄씩)
- DDL : 데이터 정의어
  - DBA : table, view, sequence, PL/SQL
  - CREATE : 생성
  - DROP : 삭제(파일 삭제)
  - ALTER : 수정
  - RENAME : 이름변경
  - TRUNCATE : 잘라내기(파일 유지)
- TCL : 트랜잭션 제어(일괄처리)
  - COMMIT : 정상수행
  - ROLLBACK : 취소(*이미 저장되면 취소 못함)

# SQL문 작성 방법
- 대소문자 구분X : 저장된 데이터는 대소문자를 구분하지만 명령어는 대소문자 구분하지 않음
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

## 필수조건
#### 형식
```
SELECT() FROM table명
```
- ()부분에 들어갈 내용
  - 필요한 데이터 : ```컬럼명1, 컬럼명2, 컬럼명3...```
  - 전체 데이터 : ```*```
#### 활용
  - 전체 가져오기
```
select * from emp;
```
  - 원하는 컬럼만 가져오기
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
#### 형식
```
WHERE 조건(if) 
GROUP BY 그룹컬럼
HAVING 그룹 조건
ORDER BY 컬럼명(ASC|DESC)
```
  - 옵션들의 순서 틀리면 오류발생
#### 활용
- ORDER BY : 정렬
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
- ```||``` : 문자열 결합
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
