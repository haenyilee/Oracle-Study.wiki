# 단일행함수 VS 복수행함수
- 단일행함수 : 한줄씩(ROW) 바꿔나가는 함수
  - 예) 한줄씩 검색해서 NULL값을 없애라(변환함수)
- 복수행함수 : 전체 ROW를(열)를 대상으로 데이터를 가져오는 함수
  - 예) 부서번호가 10번은 사람들을 찾아라 => 부서번호 열 전체를 검색해야함

# 단일행함수
![](https://img1.daumcdn.net/thumb/R800x0/?scode=mtistory2&fname=https%3A%2F%2Ft1.daumcdn.net%2Fcfile%2Ftistory%2F23133E34550799AE17)


# 문자 함수
## 변환함수
```
SQL> SELECT ename,UPPER(ename),LOWER(ename),INITCAP(ename) FROM emp;

ENAME                UPPER(ENAME)         LOWER(ENAME)         INITCAP(ENAME)
-------------------- -------------------- -------------------- --------------------
SMITH                SMITH                smith                Smith
```

- ```UPPER``` : 대문자로 변환시켜주는 함수

- ```LOWER``` : 소문자로 변환시켜주는 함수

- ```INITCAP``` : 첫글자만 대문자로 바꿔줌

## 제어함수
```
SQL> SELECT ename,LENGTH(ename),LENGTHB(ename) FROM emp;

ENAME                LENGTH(ENAME) LENGTHB(ENAME)
-------------------- ------------- --------------
SMITH                            5              5
ALLEN                            5              5
WARD                             4              4
```



- ```LENGTH``` : 문자의 갯수 카운트
```
SQL> SELECT LENGTH('HONG'),LENGTH('홍길동') FROM DUAL;

LENGTH('HONG') LENGTH('홍길동')
-------------- ----------------
             4                3
```

- ```LENGTHB``` : Byte 갯수 카운트
  - 한글은 한글자를 3Byte로 인식
  - 자주 쓰이지 않음
```
SQL> SELECT LENGTHB('HONG'),LENGTHB('홍길동') FROM DUAL;

LENGTHB('HONG') LENGTHB('홍길동')
--------------- -----------------
              4                 9
```


## 기타함수

# 숫자 관련 함수들
# 날짜 관련 함수들
# 형 변환 함수
# 일반 함수
# 정규식(Regular Expression) 함수로 다양한 조건 조회하기
# 11g에서 추가된 정규식 함수