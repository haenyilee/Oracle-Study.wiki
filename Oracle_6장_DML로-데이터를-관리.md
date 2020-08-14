6장 DML로 데이터를 관리하는 방법을 배웁니다

# INSERT(새로운 데이터 입력하기)
(#전체-추가)
(#원하는-데이터만 추가)
#다른-테이블에-있는-데이터-전체를-추가
#같은-데이터를-여러-테이블에-저장



### 전체 추가
```
INSERT INTO table_name VALUES(값1,값2,....)
```
- 문자, 날짜는 ```' '``` 작성 필수
- 데이터베이스 순서대로 입력

### 원하는 데이터만 추가
```
INSERT INTO table_name (컬럼명1,컬럼명2...) VALUES(값1,값2,....)
```
- NULL값이 허용할때 사용이 가능하다

### 다른 테이블에 있는 데이터 전체를 추가
```
INSERT INTO table_name 
SELECT * FROM table_name
```
### 같은 데이터를 여러 테이블에 저장

```
INSERT ALL
```


### INSERT연습
#### 1. 테이블 카피
- 데이터는 COPY X, 테이블 형식만 COPY하기 => 어떤 문장이던 WHERE 조건에 false가 나오는 조건을 주면됨
```
-- 실행
CREATE TABLE dept_test
AS SELECT * FROM dept
WHERE 1=2;
```
```
-- 결과
SQL> CREATE TABLE dept_test
  2  AS SELECT * FROM dept
  3  WHERE 1=2;

Table created.

SQL> SELECT * FROM dept_test;

no rows selected

SQL> DESC dept_test
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                             NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)
```
#### 2. 데이터 전체 추가
- 50, 영업부, 서울 데이터 추가하기
- 60, 기획부, 부산 데이터 추가하기
```
-- 실행
INSERT INTO dept_test VALUES(50,'영업부','서울');
INSERT INTO dept_test VALUES(60, '기획부','부산');
COMMIT;
```
```
-- 결과
SQL> INSERT INTO dept_test VALUES(50,'영업부','서울');
1 row created.

SQL> INSERT INTO dept_test VALUES(60, '기획부','부산');
1 row created.

SQL> COMMIT;
Commit complete.

SQL> SELECT * FROM dept_test;

    DEPTNO DNAME                        LOC
---------- ---------------------------- --------------------------
        50 영업부                       서울
        60 기획부                       부산
```
#### 3. 부분적으로 추가하기
- 부서번호랑, 부서이름만 있는 데이터 추가하기

```
-- 실행
INSERT INTO dept_test (deptno,dname) VALUES(70,'총무부');
```
```
-- 결과
SQL> INSERT INTO dept_test (deptno,dname) VALUES(70,'총무부');
1 row created.

SQL> COMMIT;
Commit complete.

SQL> SELECT * FROM dept_test;

    DEPTNO DNAME                        LOC
---------- ---------------------------- --------------------------
        50 영업부                       서울
        60 기획부                       부산
        70 총무부
```
#### 4. 부분적으로 추가하기
- DEPT테이블의 데이터 가져오기
```
-- 실행
INSERT INTO dept_test SELECT * FROM dept;
```
```
-- 결과
SQL> INSERT INTO dept_test SELECT * FROM dept;
4 rows created.

SQL> COMMIT;
Commit complete.

SQL> SELECT * FROM dept_test;

    DEPTNO DNAME                        LOC
---------- ---------------------------- --------------------------
        50 영업부                       서울
        60 기획부                       부산
        70 총무부
        10 ACCOUNTING                   NEW YORK
        20 RESEARCH                     DALLAS
        30 SALES                        CHICAGO
        40 OPERATIONS                   BOSTON

7 rows selected.
```

#### 5. 테이블 두 개 만들어서 dept테이블 데이터 전체 집어넣기
- 테이블 만들기(데이터없이 형태만)
```
CREATE TABLE dept_test1
AS SELECT * FROM dept WHERE 1=2;
CREATE TABLE dept_test2
AS SELECT * FROM dept WHERE 1=2;
/* 커밋 날리지 않아도 자동저장됨 */
```
- 테이블 두 군데(teset1,test2)에 dept테이블 동시에 집어넣기
```
-- 실행
INSERT ALL 
INTO dept_test1 VALUES(deptno,dname,loc)
INTO dept_test2 VALUES(deptno,dname,loc)
SELECT * FROM dept;
```


#### 5. 부서별로 나눠서 emp 테이블 만들기
- 부서별로 나눠서 형식만 있는 표 만들기
```
-- 실행
CREATE TABLE emp10
AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp20
AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp30
AS SELECT * FROM emp WHERE 1=2;
```
- 나눠서 모든 칼럼의 값 집어넣기
```
INSERT ALL 
WHEN deptno=10 
THEN INTO emp10 VALUES(empno,ename,job,mgr,hiredate,sal,comm,deptno)
WHEN deptno=20 
THEN INTO emp20 VALUES(empno,ename,job,mgr,hiredate,sal,comm,deptno)
WHEN deptno=30 
THEN INTO emp30 VALUES(empno,ename,job,mgr,hiredate,sal,comm,deptno) 
SELECT * FROM emp;
```


- 나눠서 일부 칼럼의 값 집어넣기
```
-- 실행
CREATE TABLE emp100
AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp200
AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp300
AS SELECT * FROM emp WHERE 1=2;
```
```
INSERT ALL 
WHEN deptno=10 
THEN INTO emp100(empno,ename,job,hiredate,deptno)
WHEN deptno=20 
THEN INTO emp200(empno,ename,job,hiredate,deptno)
WHEN deptno=300
THEN INTO emp30(empno,ename,job,hiredate,deptno) 
SELECT empno,ename,job,hiredate,deptno FROM emp;
```


#### 6. 입사월별로 나눠서 emp 테이블 4개 만들기
- 테이블 만들기 
```
CREATE TABLE emp1 AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp2 AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp3 AS SELECT * FROM emp WHERE 1=2;
CREATE TABLE emp4 AS SELECT * FROM emp WHERE 1=2;
```

- 월별로 분리해서 값 집어넣기
```
INSERT ALL 
WHEN TO_CHAR(hiredate,'MM') BETWEEN 01 AND 03 THEN INTO emp1
WHEN TO_CHAR(hiredate,'MM') BETWEEN 04 AND 06 THEN INTO emp2
WHEN TO_CHAR(hiredate,'MM') BETWEEN 07 AND 09 THEN INTO emp3
WHEN TO_CHAR(hiredate,'MM') BETWEEN 10 AND 12 THEN INTO emp4 
SELECT * FROM emp;
```




# UPDATE
- 데이터수정
```
UPDATE table_name SET
컬럼명=변경할값, 컬럼명=변경할 값....
------------------------------------- 뒤에 조건 없으면 전체 데이터가 변경됨
[WHERE 조건]
```



# DELETE
- 데이터 삭제
```
DELETE FROM table_name
------------------------- 뒤에 조건 없으면 전체 데이터가 삭제됨
[WHERE 조건]
```


# MERGE
# UPDATE 조인
# TRANSACTION 관리하기