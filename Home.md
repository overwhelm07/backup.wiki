Welcome to the backup wiki!
SWFC 교육 OJT 일지 (14일차)
y소속(부서명)	스마트IT팀	사번	18050221	이름	김정헌

과 정 명	`18년 하반기 SWFC 생산기술트랙 과정 
작 성 일	11월 8일 (목)	교과목명	고급 C 알고리즘
교육 내용
요 약		ㅇㅇ
교육훈련
내    용	지난 시간 정리
Select절 Subquery 절은 괄호

단일행 다중행 다중열

일반쿼리 상관subquery (외부쿼리와 직접 연결됨 단독적 실행 X)

Group by절에서는 서브쿼리를 사용X 나머지는 모두 사용 가능

Where 절과 having절은 다른 연산자를 이용하여 비교해야함.

단일행은 단일 연산자 = > <
다중행은 다중 연산자 in any(=some)는 or 성격 all은 and 성격 
Exsits는 subquery반환 데이터만 있으면

   최초 서브쿼리에서 조회된 행의 수만큼 반복한다. But 중복된 데이터가 많을 시에 cache로 관리

Subquery는 order by 사용X but from절에서는 order by 사용 가능 (inline view)
그 이유는 top&analysis를 구현하기 위해 

Top&analysis를 구현하기 위해서는 rownum 이라는 수도컬럼을 사용해야함.
계층적 쿼리 (오라클에서만 제공) 대칭절 start with  connect by



Insert 삽입할 때 not null 제약조건을 가진 column은 반드시 넘겨줘야 한다.
날짜데이터를 삽입할 때는 포맷을 잘 지켜야 한다.
그리고 삽입할 때 테이블 컬럼 순서에 맞게 넘겨줘야 한다.

CHAP11.
트랜잭션이란?
더 이상 분할할 수 없는 최소 수행 단위
한 개 이상의 DML
ALL OR NOTHING

트랜잭션 제어를 위해 TCL명령문을 알아야 한다.
DDL, DCL 명령어는 critical하고 관리 영역이고 autocommit이 되기 때문에 일반 DML작업과 별개로 작업을 수행해야 한다.

Redo :재실행 (백업 리커버리 영역)
Undo :실행취소

Commit, rollback 모두 트랜잭션이 종료되는 TCL이다.
Savepoint 트랜잭션을 종료하는 것이 아닌 특정 시점을 저장하는 명령.

Rollback to savepoint 명칭

	읽기 일관성
현재 변경중인 데이터는 해당 세션에서만 확인가능 다른 세션은 commit될 때까지 확인 불가 

LOCK이란?
데이터 잠금
조작중인 데이터를 다른 세션이 조작할 수 없음

Shared lock (select하는 중에 다른 세션에 테이블 조회가능 but 변경 금지)
테이블 단위로 걸린다. [트랜잭션 단위 X]

exclusive lock (나혼자만 쓰겠다.) [트랜잭션이 끝날 때 까지 유지된다.]
행단위로 걸린다.
Dml에 기본적으로 잠금이 적용된다.




DeadLock 회피하는 기법
트랜잭션의 길이를 짧게 쓴다.
작업의 순서를 알맞게 정한다.

Chap12. 데이터 정의어 (AUTO COMMIT)

Create, alter, drop, truncate

스키마: 각각의 사용자별로 제공되는 가상의 논리적 저장소

테이블 만들기 어려운 이유
1)	이 테이블에 데이터 건수와 어느정도의 속도로 데이터가 쌓일지 등 전체적인 DISK IO를 고려한다.

2)	올바른 데이터가 만들어질 수 있도록 보장할 수 있는 테이블을 만들기 위해서는 데이터의 특성 및 비즈니스 요건 등을 잘 이해하고 있어야 한다.

create table emp2
as
select * from emp
where 1 = 2;
테이블 복사는 되는데 그 외에 부수적인 세부 속성들은 복사가 되지 않는다.
 




데이터 타입
문자 : char, varchar2, nchar, nvarchar2
숫자 : number, binary_float, binary_double
Long, raw : long, long raw, raw
날짜 : date, timestamp, interval
LOB : BLOB, CLOB< NCLOB, BFILE
ROWID : ROWID, UROWID

CHAP14. 제약 조건
제약 조건이란?
테이블 열에 저장될 데이터의 특성, 조건을 지정 

Integrity 무결성, consistency 일관성 두가지가 보장되어야지 정상적인 DB

일관성
1)	현실에 있는 유의미한 데이터가 반영되어야 한다.
2)	중복된 데이터는 반드시 값이 일치해야 한다. (일관성이 깨지면 안됨)

   무결성
1)	영역 무결성(domain integrity)
열에 저장되는 값의 적정 여부를 확인.(NULL여비 적절한 형식의 데이터)
2)	개체 무결성(entity integrity)
unique, primary key
기본키는 반드시 값을 갖고 있어야 한다.(유일함, 식별 가능)
3)	참조 무결성(referential integrity)
자식테이블은 반드시 부모테이블을 참조해야 한다.
	자신의 FK가 부모의 PK나 Unique제약을 참조함으로써 참조 무결성을 지킨다.
로직을 포함할 수 있는 PL SQL을 이용해서 데이터를 온전히 지킬 수 있음.










제약 조건이란?
테이블 열에 저장될 데이터의 특성, 조건을 지정

NOT NULL: 지정한 열에 NULL을 허용하지 않습니다. NULL을 제외한 데이터의 중복은 허용됩니다.

UNIQUE(NULL 허용): 지정한 열이 유일한 값을 가져야 합니다. 단 NULL은 값의 중복에서 제외됩니다. 

PRIMARY KEY: 지정한 열이 유일한 값이면서 NULL을 허용하지 않습니다. PK는 테이블에 하나만 지정 가능합니다.

FOREIGN KEY: 다른 테이블의 열을 참조하여 존재하는 값만 입력할 수 있습니다. 부모와 자식을 명시해주기 위해 존재.

CHECK: 설정한 조건식을 만족하는 데이터만 입력 가능합니다.

PRIMARY KEY: 어떤 컬럼을 적용을 해야 할까??
반드시 값이 존재하고 각 행을 식별할 수 있는 컬럼 
업무적으로 가장 많이 사용되어지는 컬럼
크기가 작으면 좋고 변경이 거의 없으면 좋다. 

후보키 
대체키 : UNIQUE제약조건
기본키 : 후보키중 기본키 (자동으로 UNIQUE, INDEX 자동 생성됨)
제약조건은 아래 쿼리로 확인할 수 있다.
select table_name, constraint_name, constraint_type
from user_constraints
where table_name = 'DEPT2'; 

Table space Structrue
System: DB운영 유지보수에 필요한 여러 메타 정보들 
	이러한 메타 정보들을 Data dictionary


[일반]
User_xxx: 현재 로그인한 테이블
ALL_XXX
----------------------------------------

[DBA]
DBA_XXX
V$_XXX : 성능 관련된 영역
Users 
Temp
Undo : 롤백할 때 Undo영역에서 참조함.

Table level 제약조건, column level 제약조건
--컬럼명 제약조건
create table dept2(
deptno number(2) constraint dept2_deptno_pk primary key
,dname varchar2(14)
,loc varchar2(13)
);

--테이블 제약조건
create table dept2(
deptno number(2)
,dname varchar2(14)
,loc varchar2(13)
,constraint dept2_deptno_pk primary key (deptno)
);

--복합키를 사용할 목적으로 테이블 제약조건을 사용한다.
create table dept2(
deptno number(2)
,dname varchar2(14)
,loc varchar2(13)
,constraint dept2_deptno_pk primary key (deptno, loc)
);

자식은 존재하는 부모로 반드시 가져야 한다. But NULL도 가질 수 있다.

*Unique 제약조건 
오라클은 unique로도 인덱스와 동일한 효과를 볼 수 있다. 
  
*Not null조건은 테이블 레벨로 정의할 수 없다.











 




비    고
(느낀점)	오늘은 구간합의 최소값 최대값을 빠르게 구하도록 데이터를 세그먼트 트리에 관리하는 방법을 배웠습니다. 트리를 구성하는 메소드 build와 update는 재귀를 통해서 트리를 형성하는 테크닉이었는데 다른 문제에서도 능숙하게 적용할 수 있도록 이와 유사한 문제들을 더 풀어봐야겠습니다.

