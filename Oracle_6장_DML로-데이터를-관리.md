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
1. 테이블 카피
- 데이터는 COPY X, 테이블 형식만 COPY하기 => 어떤 문장이던 false가 나오는 조건을 주면됨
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
2. 데이터 전체 추가



```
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