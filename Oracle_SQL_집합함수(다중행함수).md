# 집합함수
- 세로 COLUMN으로만 계산함(다중행함수)
- 가로는 직접 연산 처리해야함(단일행함수)

```
-- emp 전체 통계
SQL> SELECT MAX(sal) "최대급여", MIN(sal) "최소급여", COUNT(*) "사원수", SUM(sal) "급여 총합", AVG(sal) "급여평균" FROM emp;

  최대급여   최소급여     사원수  급여 총합   급여평균
---------- ---------- ---------- ---------- ----------
      5000        800         14      29025 2073.21429


-- 10,20,30 그룹별로 인원수, 급여합, 급여평균 출력하시오
SELECT deptno, COUNT(*), SUM(sal), AVG(sal) FROM emp GROUP BY deptno;
SELECT COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=10;
SELECT COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=20;
SELECT COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=30;

-- [ERROR!] 싱글function이 포함되어 있음
SELECT deptno, COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=10;
SELECT deptno, COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=10;
SELECT deptno, COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=20;
SELECT deptno, COUNT(*), SUM(sal), AVG(sal) FROM emp WHERE deptno=30;


-- 입사년도별로  인원수, 급여합, 급여평균 출력하시오
SELECT TO_CHAR(hiredate,'YYYY'),COUNT(*),SUM(sal),AVG(sal) FROM emp GROUP BY TO_CHAR(hiredate,'YYYY');

-- [ERROR!]
SELECT COUNT(*),SUM(sal),AVG(sal) FROM emp GRUOP BY SUBSTR(hiredate,1,2);


-- 부서별로 급여의 합, 평균을 구한다 **조건: 전체 평균보다 많이 받는 부서만 출력**
SELECT deptno,COUNT(*),SUM(sal),AVG(sal) FROM emp GROUP BY deptno HAVING AVG(sal)>(SELECT AVG(sal) FROM emp);
```

#### ```COUNT``` : 갯수
- 로그인, ID 중복 체크에 주로 쓰임
- COUNT(*) : NULL값을 포함
- COUNT(컬럼명) : NULL값을 제외
- 그룹이던가 그룹함수로만 써야함 => 전체통계라서?....

```
SQL> SELECT COUNT(*), COUNT(mgr),COUNT(comm) FROM emp;

  COUNT(*) COUNT(MGR) COUNT(COMM)
---------- ---------- -----------
        14         13           3

SELECT COUNT(ename) FROM emp;

```

#### ```MAX``` : 최대값
- 자동 증가 번호



```MIN```
```AVG```
```SUM```
```ROLLUP```
```CUBE```
```RANK```
```DENSE_RANK```