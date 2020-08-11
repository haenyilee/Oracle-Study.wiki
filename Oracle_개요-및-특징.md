- ajax(비동기화 자바스크립트 and XML) : 가상메모리에 들어가있어서 파싱불가능(해킹뿐)

- Oracle은 Database의 중개자 : RDMS
- Oracle은 중형 DB

- Oracle의 저장구조를 알아야 제어할 수 있다.
  - 일반 변수는 Stack(낱개구조), Array(연속적 구조), Class(병렬 구조)로 저장됨
  - 오라클은 Table형태로 저장됨

- 오라클의 Table은 일반 파일이라고 생각하면 됨
  - 일반 : [폴더]안에 [파일] 저장 => 제어가 어려움
  - 오라클 : [데이터베이스]안에 [테이블]저장 => 제어가 쉬움
    - 오라클깔면 [XE]라는 전역데이터베이스가 자동 생성됨
    ```JAVA
    // 오라클 주소
    String url="jdbc:oracle:thin:@localhost:1521:XE";
    ```
      - 오라클 데이터는 인터넷에 저장되어있다고 생각하면 쉬움, 그래서 URL통해서 매번 연결해야함

- 오라클의 Table형태는 2차원임
![](https://lh3.googleusercontent.com/proxy/ZhV3lLkvVIw2sD2M1WL27r4bGay2YGG8lmhD1NfuVc-sZxkAdUY-OmLG0nkIpJpNEa0xSdQsJ4TrixeX5v69dZh_EwUTycbNDWHq2Fx4YA1b6J51WUX3mY6HlvkoTs8GpeY43JWwlWnloI19X28t1zPX_mEm9slvT1WSVEx1AWS5IbANsotOZqsERgwGAQKOXLO8A64)
  - 맨윗줄 : Column 
    - 자바에서는 멤버변수의 기능을 수행함
  - 행(1행제외) : Row, Record, Tuple(*튜플여러개 = cardinality) 
     => row가 제어 단위임(한줄이 세트로 움직임)
  - 열(1열제외) : 도메인

- 유형
  - VARCHAR2(10) : 가변길이 문자데이터, 10자리까지의 글자
  - NUMBER(4) : 숫자데이터 , 0~4자리까지의 정수
  - NUMBER(7,2) : 숫자데이터 , '전체 7자리 + 소수점 이하 2자리'의 실수 데이터
  - DATE : 날짜 형식

- 기타
```
javaDev폴더에 있는 emp 메모장 테이블 만드는 법
SQL> @c:\javaDev\emp
끝
```