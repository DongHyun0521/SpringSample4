# Spring MVC 게시판 (MyBatis)

JSP 게시판을 **Spring MVC + MyBatis**로 옮긴 실습입니다.
Controller / Service / DAO로 계층을 나누고, SQL은 Java 코드에서 빼서 MyBatis 매퍼 XML에 모았습니다.

## 주요 기능
- **회원**: 회원가입(Ajax 아이디 중복 확인), 로그인 (세션)
- **게시판**: 검색(제목·내용·작성자) + 10개 단위 페이징(jQuery twbsPagination), 글 쓰기, 상세, 수정, 삭제(`del` 플래그)
- **답글**: `ref` / `step` / `depth` 구조. 같은 묶음의 뒤 글 순서를 한 칸씩 밀고 끼워 넣습니다.
- **댓글**: 글 상세 화면에서 작성·조회

## 기술 스택
Java, Spring MVC 5.3, MyBatis, PostgreSQL, JSP / JSTL, jQuery, Maven, Eclipse + Tomcat

## 구조
```
src/main/java/com/mbc/pro/
├── controller/  BbsController, MemberController
├── service/     BbsService, BbsCommentService, MemberService (+ Impl)
├── dao/         BbsDao, BbsCommentDao, MemberDao (+ Impl, SqlSession)
└── dto/         BbsDto, BbsParam(검색·페이지), BbsComment, MemberDto
src/main/java/sqls/       Bbs.xml, Member.xml, bbsComment.xml (MyBatis 매퍼), bbsComment (테이블 SQL)
src/main/webapp/WEB-INF/  spring/(DB·MVC 설정), views/
```

## 실행 방법
1. PostgreSQL에 `mydb`와 member, bbs, bbsComment 테이블을 만듭니다.
2. `src/main/java/properties/jdbc.properties`의 접속 정보를 자기 환경에 맞게 바꿉니다.
3. Eclipse에서 Maven 프로젝트로 가져와 Tomcat에서 실행합니다.

## 같은 게시판을 구조를 바꿔 가며 만든 실습 시리즈
| 단계 | 저장소 | 구조 |
|---|---|---|
| 1 | [JSPModelOne](https://github.com/DongHyun0521/JSPModelOne) | JSP가 요청 처리와 화면을 모두 담당 (Model 1) |
| 2 | [JSPModelTwo](https://github.com/DongHyun0521/JSPModelTwo) | 서블릿 컨트롤러 + JSP 화면 분리 (Model 2, MVC) |
| 3 | [SpringSample4](https://github.com/DongHyun0521/SpringSample4) | Spring MVC + MyBatis, Controller / Service / DAO 계층 분리 |
| 4 | [ProjectSample](https://github.com/DongHyun0521/ProjectSample) | 3단계에 공통 레이아웃과 회원 흐름을 더해 하나의 사이트로 정리 |

## 과정
MBC 아카데미 컴퓨터 교육센터 종로본점
[에스트래픽] 스마트 모빌리티 DX Academy (한국지능형교통체계협회)
2025.11.04 ~ 2026.05.07 (125일, 1000시간)
