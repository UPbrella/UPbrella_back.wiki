<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta http-equiv="X-UA-Compatible" content="IE=edge">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="generator" content="Asciidoctor 2.0.10">

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
</head>
<body class="book toc2 toc-left">
<div id="header">
<h1>Upbrella REST API 문서</h1>
<div id="toc" class="toc2">

## Table of Contents

<ul class="sectlevel1">
<li><a href="#Common-API">공통 API</a>
<ul class="sectlevel2">
<li><a href="#_host">Host</a></li>
<li><a href="#HTTP-STATUS-CODE">HTTP status codes</a></li>
<li><a href="#_common_response">Common Response</a></li>
</ul>
</li>
<li><a href="#User-API">유저 API</a>
<ul class="sectlevel2">
<li><a href="#_카카오_소셜_로그인">카카오 소셜 로그인</a></li>
<li><a href="#_회원_가입">회원 가입</a></li>
<li><a href="#_로그인_유저_정보_조회">로그인 유저 정보 조회</a></li>
<li><a href="#_유저_목록_조회">유저 목록 조회</a></li>
<li><a href="#_사용자가_빌린_우산_조회">사용자가 빌린 우산 조회</a></li>
<li><a href="#_사용자_대여_내역_조회">사용자 대여 내역 조회</a></li>
</ul>
</li>
<li><a href="#Umbrella-API">우산 API</a>
<ul class="sectlevel2">
<li><a href="#_전체_우산_현황_조회">전체 우산 현황 조회</a></li>
<li><a href="#_지점_우산_현황_조회">지점 우산 현황 조회</a></li>
<li><a href="#_우산_추가">우산 추가</a></li>
<li><a href="#_우산_정보_수정">우산 정보 수정</a></li>
<li><a href="#_우산_삭제">우산 삭제</a></li>
</ul>
</li>
<li><a href="#Rent-API">대여 API</a>
<ul class="sectlevel2">
<li><a href="#_대여_폼_데이터_조회">대여 폼 데이터 조회</a></li>
<li><a href="#_우산_대여_신청">우산 대여 신청</a></li>
<li><a href="#_우산_반납_신청">우산 반납 신청</a></li>
<li><a href="#_우산_대여_기록_조회">우산 대여 기록 조회</a></li>
<li><a href="#_신고_내역_조회용">신고 내역 조회용</a></li>
<li><a href="#_개선_요청_내역_조회">개선 요청 내역 조회</a></li>
</ul>
</li>
<li><a href="#Store-API">협업 지점 API</a>
<ul class="sectlevel2">
<li><a href="#_협업지점_상세_조회">협업지점 상세 조회</a></li>
<li><a href="#_현_위치에서_보여지는_협업_지점_목록">현 위치에서 보여지는 협업 지점 목록</a></li>
<li><a href="#_우산의_현_위치_조회">우산의 현 위치 조회</a></li>
<li><a href="#_관리자_페이지에서_전체_협업_지점_조회">관리자 페이지에서 전체 협업 지점 조회</a></li>
<li><a href="#_협업지점의_이미지_업로드">협업지점의 이미지 업로드</a></li>
<li><a href="#_협업지점의_이미지_삭제">협업지점의 이미지 삭제</a></li>
<li><a href="#_관리자_페이지에서_새로운_협업_지점_등록">관리자 페이지에서 새로운 협업 지점 등록</a></li>
<li><a href="#_관리자_페이지에서_협업_지점_변경">관리자 페이지에서 협업 지점 변경</a></li>
<li><a href="#_관리자_페이지에서_협업_지점_삭제">관리자 페이지에서 협업 지점 삭제</a></li>
<li><a href="#_대분류_추가">대분류 추가</a></li>
<li><a href="#_대분류_조회">대분류 조회</a></li>
<li><a href="#_대분류_삭제">대분류 삭제</a></li>
<li><a href="#_소분류_추가">소분류 추가</a></li>
<li><a href="#_소분류_조회">소분류 조회</a></li>
<li><a href="#_소분류_삭제">소분류 삭제</a></li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<div class="sect1">
<h2 id="Common-API"><a class="link" href="#Common-API">공통 API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_host"><a class="link" href="#_host">Host</a></h3>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">환경</th>
<th class="tableblock halign-left valign-top">Host</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Develop</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>dev-api.upbrella.co.kr</code></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Production</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>api.upbrella.co.kr</code></p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="HTTP-STATUS-CODE"><a class="link" href="#HTTP-STATUS-CODE">HTTP status codes</a></h3>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">상태 코드</th>
<th class="tableblock halign-left valign-top">설명</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>200 OK</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">성공</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>400 Bad Request</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">잘못된 요청</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>401 Unauthorized</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">비인증 상태</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>403 Forbidden</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">권한 거부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>404 Not Found</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">존재하지 않는 요청 리소스</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>500 Internal Server Error</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">서버 에러</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_common_response"><a class="link" href="#_common_response">Common Response</a></h3>
<div class="sect3">
<h4 id="_response_fields"><a class="link" href="#_response_fields">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>data</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>code</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 코드</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>message</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 메시지</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>status</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태</p></td>
</tr>
</tbody>
</table>
<div class="sect4">
<h5 id="_response_example"><a class="link" href="#_response_example">Response Example</a></h5>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 106

{
  "status" : "success",
  "code" : 200,
  "message" : "요청 성공 메시지",
  "data" : "upbrella"
}</code></pre>
</div>
</div>
</div>
<div class="sect4">
<h5 id="_response_error_example"><a class="link" href="#_response_error_example">Response Error Example</a></h5>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 106

{
  "status" : "fail",
  "code" : 400,
  "message" : "잘못된 요청입니다.",
  "data" : "umbrella"
}</code></pre>
</div>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="User-API"><a class="link" href="#User-API">유저 API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_카카오_소셜_로그인"><a class="link" href="#_카카오_소셜_로그인">카카오 소셜 로그인</a></h3>
<div class="sect3">
<h4 id="_http_request"><a class="link" href="#_http_request">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /users/login?code=1kdfjq0243f HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response"><a class="link" href="#_http_response">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 103

{
  "status" : "success",
  "code" : 200,
  "message" : "카카오 로그인 성공",
  "data" : null
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_회원_가입"><a class="link" href="#_회원_가입">회원 가입</a></h3>
<div class="sect3">
<h4 id="_http_request_2"><a class="link" href="#_http_request_2">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /users/join HTTP/1.1
Content-Type: application/json
Content-Length: 122
Host: api.upbrella.co.kr

{
  "name" : "바나나",
  "phoneNumber" : "010-8413-1325",
  "bank" : "SC제일",
  "accountNumber" : "100-106-100549"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields"><a class="link" href="#_request_fields">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>phoneNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">연락처</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>bank</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">은행</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>accountNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">계좌 번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_2"><a class="link" href="#_http_response_2">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 106

{
  "status" : "success",
  "code" : 200,
  "message" : "카카오 회원가입 성공",
  "data" : null
}</code></pre>
</div>
</div>
</div>
</div>
<div class="sect2">
<h3 id="_로그인_유저_정보_조회"><a class="link" href="#_로그인_유저_정보_조회">로그인 유저 정보 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_3"><a class="link" href="#_http_request_3">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /users/loggedIn HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_3"><a class="link" href="#_http_response_3">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 191

{
  "status" : "success",
  "code" : 200,
  "message" : "로그인 유저 정보 조회 성공",
  "data" : {
    "id" : 1,
    "name" : "사용자",
    "phoneNumber" : "010-0000-0000"
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_2"><a class="link" href="#_response_fields_2">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>phoneNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 전화번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_유저_목록_조회"><a class="link" href="#_유저_목록_조회">유저 목록 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_4"><a class="link" href="#_http_request_4">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /users HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_4"><a class="link" href="#_http_response_4">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1414

{
  "status" : "success",
  "code" : 200,
  "message" : "회원 목록 정보 조회 성공",
  "data" : {
    "users" : [ {
      "id" : 9248,
      "socialId" : 6997,
      "name" : "고구마",
      "phoneNumber" : "010-5897-8597",
      "bank" : "제주",
      "accountNumber" : "998-113-100007",
      "adminStatus" : false
    }, {
      "id" : 8744,
      "socialId" : 8956,
      "name" : "귤도라지",
      "phoneNumber" : "010-1041-5563",
      "bank" : "새마을",
      "accountNumber" : "998-183-100066",
      "adminStatus" : true
    }, {
      "id" : 5602,
      "socialId" : 4600,
      "name" : "자두",
      "phoneNumber" : "010-1421-1063",
      "bank" : "광주",
      "accountNumber" : "177-898-101647",
      "adminStatus" : false
    }, {
      "id" : 8478,
      "socialId" : 6259,
      "name" : "무화과",
      "phoneNumber" : "010-2450-1022",
      "bank" : "SC제일",
      "accountNumber" : "244-111-100002",
      "adminStatus" : true
    }, {
      "id" : 987,
      "socialId" : 2008,
      "name" : "사과",
      "phoneNumber" : "010-1068-7783",
      "bank" : "수협",
      "accountNumber" : "128-110-138144",
      "adminStatus" : false
    }, {
      "id" : 5212,
      "socialId" : 2640,
      "name" : "배추",
      "phoneNumber" : "010-1009-2391",
      "bank" : "제주",
      "accountNumber" : "239-128-100002",
      "adminStatus" : true
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_3"><a class="link" href="#_response_fields_3">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 정보 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].socialId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 소셜 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].phoneNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 전화번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].bank</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">은행 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].accountNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 계좌 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>users[].adminStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">관리자 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_사용자가_빌린_우산_조회"><a class="link" href="#_사용자가_빌린_우산_조회">사용자가 빌린 우산 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_5"><a class="link" href="#_http_request_5">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /users/loggedIn/umbrella HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_5"><a class="link" href="#_http_response_5">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 136

{
  "status" : "success",
  "code" : 200,
  "message" : "사용자가 빌린 우산 조회 성공",
  "data" : {
    "uuid" : 2579
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_4"><a class="link" href="#_response_fields_4">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_사용자_대여_내역_조회"><a class="link" href="#_사용자_대여_내역_조회">사용자 대여 내역 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_6"><a class="link" href="#_http_request_6">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /users/histories HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_6"><a class="link" href="#_http_response_6">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1188

{
  "status" : "success",
  "code" : 200,
  "message" : "사용자 대여 목록 조회 성공",
  "data" : {
    "histories" : [ {
      "umbrellaUuid" : 3800,
      "rentedAt" : "2023-06-15 11:48:53",
      "rentedStore" : "커피빈",
      "returnAt" : "2023-11-28 20:00:48",
      "refunded" : false,
      "returned" : true
    }, {
      "umbrellaUuid" : 1081,
      "rentedAt" : "2023-11-24 08:15:19",
      "rentedStore" : "커피마마",
      "returnAt" : "2023-03-10 11:30:01",
      "refunded" : true,
      "returned" : false
    }, {
      "umbrellaUuid" : 854,
      "rentedAt" : "2024-05-22 07:56:30",
      "rentedStore" : "탐앤탐스",
      "returnAt" : "2023-02-14 07:26:23",
      "refunded" : true,
      "returned" : false
    }, {
      "umbrellaUuid" : 3510,
      "rentedAt" : "2022-12-10 08:28:04",
      "rentedStore" : "커피마마",
      "returnAt" : "2024-01-21 17:15:21",
      "refunded" : true,
      "returned" : true
    }, {
      "umbrellaUuid" : 5127,
      "rentedAt" : "2023-09-26 14:36:31",
      "rentedStore" : "커피에반하다",
      "returnAt" : "2023-02-28 14:36:31",
      "refunded" : false,
      "returned" : false
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_5"><a class="link" href="#_response_fields_5">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 대여 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].umbrellaUuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 관리 번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].rentedAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 날짜</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].rentedStore</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 협업 지점명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].returnAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">반납한 날짜 혹은 반납 기한</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].returned</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 반납 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>histories[].refunded</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 환급 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="Umbrella-API"><a class="link" href="#Umbrella-API">우산 API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_전체_우산_현황_조회"><a class="link" href="#_전체_우산_현황_조회">전체 우산 현황 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_7"><a class="link" href="#_http_request_7">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /umbrellas?page=0&amp;size=5 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_7"><a class="link" href="#_http_response_7">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 649

{
  "status" : "success",
  "code" : 200,
  "message" : "전체 우산 현황 조회 성공",
  "data" : {
    "umbrellaResponsePage" : [ {
      "id" : 8066,
      "storeMetaId" : 1754,
      "uuid" : 9694,
      "rentable" : true
    }, {
      "id" : 5255,
      "storeMetaId" : 3591,
      "uuid" : 4322,
      "rentable" : false
    }, {
      "id" : 116,
      "storeMetaId" : 6612,
      "uuid" : 4350,
      "rentable" : false
    }, {
      "id" : 7893,
      "storeMetaId" : 8793,
      "uuid" : 427,
      "rentable" : false
    }, {
      "id" : 7512,
      "storeMetaId" : 736,
      "uuid" : 2155,
      "rentable" : true
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_6"><a class="link" href="#_response_fields_6">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].storeMetaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">보관 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 관리번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].rentable</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 가능 상태</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_지점_우산_현황_조회"><a class="link" href="#_지점_우산_현황_조회">지점 우산 현황 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_8"><a class="link" href="#_http_request_8">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /umbrellas/3141?page=0&amp;size=5 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 1. /umbrellas/{storeId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지점 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_8"><a class="link" href="#_http_response_8">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 854

{
  "status" : "success",
  "code" : 200,
  "message" : "지점 우산 현황 조회 성공",
  "data" : {
    "umbrellaResponsePage" : [ {
      "id" : 4934,
      "storeMetaId" : 3141,
      "uuid" : 3982,
      "rentable" : false
    }, {
      "id" : 4564,
      "storeMetaId" : 3141,
      "uuid" : 5665,
      "rentable" : true
    }, {
      "id" : 4148,
      "storeMetaId" : 3141,
      "uuid" : 1224,
      "rentable" : false
    }, {
      "id" : 2827,
      "storeMetaId" : 3141,
      "uuid" : 8851,
      "rentable" : true
    }, {
      "id" : 859,
      "storeMetaId" : 3141,
      "uuid" : 3912,
      "rentable" : true
    }, {
      "id" : 5400,
      "storeMetaId" : 3141,
      "uuid" : 7395,
      "rentable" : false
    }, {
      "id" : 4747,
      "storeMetaId" : 3141,
      "uuid" : 2953,
      "rentable" : false
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_7"><a class="link" href="#_response_fields_7">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].storeMetaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">보관 지점번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 관리번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaResponsePage[].rentable</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 가능 상태</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_추가"><a class="link" href="#_우산_추가">우산 추가</a></h3>
<div class="sect3">
<h4 id="_http_request_9"><a class="link" href="#_http_request_9">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /umbrellas HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 64
Host: api.upbrella.co.kr

{
  "storeMetaId" : 1185,
  "uuid" : 1425,
  "rentable" : true
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_2"><a class="link" href="#_request_fields_2">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 관리번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeMetaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentable</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 가능 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_정보_수정"><a class="link" href="#_우산_정보_수정">우산 정보 수정</a></h3>
<div class="sect3">
<h4 id="_http_request_10"><a class="link" href="#_http_request_10">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">PATCH /umbrellas/6837 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 65
Host: api.upbrella.co.kr

{
  "storeMetaId" : 4506,
  "uuid" : 2521,
  "rentable" : false
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 2. /umbrellas/{umbrellaId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_request_fields_3"><a class="link" href="#_request_fields_3">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 관리번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeMetaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentable</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 가능 여부</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_삭제"><a class="link" href="#_우산_삭제">우산 삭제</a></h3>
<div class="sect3">
<h4 id="_http_request_11"><a class="link" href="#_http_request_11">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">DELETE /umbrellas/3312 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 3. /umbrellas/{umbrellaId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="Rent-API"><a class="link" href="#Rent-API">대여 API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_대여_폼_데이터_조회"><a class="link" href="#_대여_폼_데이터_조회">대여 폼 데이터 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_12"><a class="link" href="#_http_request_12">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /rent/form/2 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 4. /rent/form/{umbrellaId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 번호 (uuid 아님)</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_9"><a class="link" href="#_http_response_9">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 231

{
  "status" : "success",
  "code" : 200,
  "message" : "대여 폼 조회 성공",
  "data" : {
    "classificationName" : "신촌",
    "rentStoreName" : "motive study cafe",
    "umbrellaUuid" : 99,
    "password" : "1234"
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_8"><a class="link" href="#_response_fields_8">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classificationName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentStoreName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 지점 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaUuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">비밀번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_대여_신청"><a class="link" href="#_우산_대여_신청">우산 대여 신청</a></h3>
<div class="sect3">
<h4 id="_http_request_13"><a class="link" href="#_http_request_13">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /rent HTTP/1.1
Content-Type: application/json
Content-Length: 134
Host: api.upbrella.co.kr

{
  "region" : "신촌",
  "storeId" : 1,
  "umbrellaId" : 1,
  "conditionReport" : "필요하다면 상태 신고를 해주세요."
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_4"><a class="link" href="#_request_fields_4">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>region</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">지역</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReport</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상태 신고</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_반납_신청"><a class="link" href="#_우산_반납_신청">우산 반납 신청</a></h3>
<div class="sect3">
<h4 id="_http_request_14"><a class="link" href="#_http_request_14">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">PATCH /rent HTTP/1.1
Content-Type: application/json
Content-Length: 110
Host: api.upbrella.co.kr

{
  "uuid" : 1,
  "storeId" : 1,
  "improvement" : "불편하셨다면 개선 사항을 입력해주세요."
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_5"><a class="link" href="#_request_fields_5">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>uuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvement</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">개선 사항</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산_대여_기록_조회"><a class="link" href="#_우산_대여_기록_조회">우산 대여 기록 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_15"><a class="link" href="#_http_request_15">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /rent/histories HTTP/1.1
Content-Type: application/json
Content-Length: 23
Host: api.upbrella.co.kr

{
  "refunded" : null
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_10"><a class="link" href="#_http_response_10">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 540

{
  "status" : "success",
  "code" : 200,
  "message" : "대여 내역 조회 성공",
  "data" : {
    "rentalHistoryResponsePage" : [ {
      "id" : 1,
      "name" : "사용자",
      "phoneNumber" : "010-1234-5678",
      "rentStoreName" : "대여점 이름",
      "rentAt" : "2023-07-18 24:00:00",
      "elapsedDay" : 3,
      "umbrellaUuid" : 30,
      "returnStoreName" : "반납점 이름",
      "returnAt" : "2023-08-08 21:54:06",
      "totalRentalDay" : 5,
      "refundCompleted" : true,
      "etc" : "기타"
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_9"><a class="link" href="#_response_fields_9">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 내역 페이지 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 내역 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].phoneNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용자 전화번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].rentStoreName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 지점 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].rentAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].elapsedDay</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대여 기간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].umbrellaUuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].returnStoreName</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">반납 지점 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].returnAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">반납 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].totalRentalDay</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">총 대여 기간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].refundCompleted</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">환불 완료 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>rentalHistoryResponsePage[].etc</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기타 사항</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_신고_내역_조회용"><a class="link" href="#_신고_내역_조회용">신고 내역 조회용</a></h3>
<div class="sect3">
<h4 id="_http_request_16"><a class="link" href="#_http_request_16">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /rent/histories/status HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_11"><a class="link" href="#_http_response_11">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 242

{
  "status" : "success",
  "code" : 200,
  "message" : "상태 신고 내역 조회 성공",
  "data" : {
    "conditionReports" : [ {
      "id" : 33,
      "umbrellaUuid" : 99,
      "content" : "content",
      "etc" : "etc"
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_10"><a class="link" href="#_response_fields_10">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReports</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">신고 내역 페이지</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReports[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">신고 내역 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReports[].umbrellaUuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReports[].content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">신고 내용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>conditionReports[].etc</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기타 사항</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_개선_요청_내역_조회"><a class="link" href="#_개선_요청_내역_조회">개선 요청 내역 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_17"><a class="link" href="#_http_request_17">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /rent/histories/improvements HTTP/1.1
Host: localhost:8080</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_12"><a class="link" href="#_http_response_12">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 317

{
  "status" : "success",
  "code" : 200,
  "message" : "개선 요청 내역 조회 성공",
  "data" : {
    "improvementReports" : [ {
      "id" : 33,
      "umbrellaUuid" : 99,
      "content" : "정상적인 시기에 반납하기가 어려울 떈 어떻게 하죠?",
      "etc" : "기타 사항"
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_11"><a class="link" href="#_response_fields_11">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvementReports</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">개선 요청 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvementReports[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">개선 요청 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvementReports[].umbrellaUuid</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvementReports[].content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">개선 요청 내용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>improvementReports[].etc</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">O</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">기타 사항</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div class="sect1">
<h2 id="Store-API"><a class="link" href="#Store-API">협업 지점 API</a></h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_협업지점_상세_조회"><a class="link" href="#_협업지점_상세_조회">협업지점 상세 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_18"><a class="link" href="#_http_request_18">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores/2 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 5. /stores/{storeId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_13"><a class="link" href="#_http_response_13">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 398

{
  "status" : "success",
  "code" : 200,
  "message" : "가게 조회 성공",
  "data" : {
    "id" : 1,
    "name" : "업브렐라",
    "businessHours" : "09:00 ~ 18:00",
    "contactNumber" : "010-0000-0000",
    "address" : "서울특별시 강남구 테헤란로 427",
    "availableUmbrellaCount" : 10,
    "openStatus" : true,
    "latitude" : 37.503716,
    "longitude" : 127.053718
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_12"><a class="link" href="#_response_fields_12">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>contactNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">연락처</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>address</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>availableUmbrellaCount</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">사용가능한 우산 개수</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>openStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">오픈 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_현_위치에서_보여지는_협업_지점_목록"><a class="link" href="#_현_위치에서_보여지는_협업_지점_목록">현 위치에서 보여지는 협업 지점 목록</a></h3>
<div class="sect3">
<h4 id="_http_request_19"><a class="link" href="#_http_request_19">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores/location?latitudeFrom=37.5666103&amp;latitudeTo=77.5666103&amp;longitudeFrom=36.9783882&amp;longitudeTo=126.9783882 HTTP/1.1
Content-Type: application/json
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitudeFrom</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도 경계 시작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitudeTo</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도 경계 종료</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitudeFrom</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도 경계 시작</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitudeTo</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도 경계 종료</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_14"><a class="link" href="#_http_response_14">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 281

{
  "status" : "success",
  "code" : 200,
  "message" : "현재 위치 기준 가게 조회 성공",
  "data" : {
    "stores" : [ {
      "id" : 1,
      "name" : "업브렐라",
      "openStatus" : true,
      "latitude" : 37.503716,
      "longitude" : 127.053718
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_13"><a class="link" href="#_response_fields_13">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].openStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">오픈 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_우산의_현_위치_조회"><a class="link" href="#_우산의_현_위치_조회">우산의 현 위치 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_20"><a class="link" href="#_http_request_20">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores/location/2 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 6. /stores/location/{umbrellaId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_http_response_15"><a class="link" href="#_http_response_15">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 168

{
  "status" : "success",
  "code" : 200,
  "message" : "현재 우산 가게 조회 성공",
  "data" : {
    "id" : 1,
    "name" : "모티브 카페 신촌점"
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_14"><a class="link" href="#_response_fields_14">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 이름</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_관리자_페이지에서_전체_협업_지점_조회"><a class="link" href="#_관리자_페이지에서_전체_협업_지점_조회">관리자 페이지에서 전체 협업 지점 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_21"><a class="link" href="#_http_request_21">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_16"><a class="link" href="#_http_response_16">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1716

{
  "status" : "success",
  "code" : 200,
  "message" : "가게 전체 조회 성공",
  "data" : {
    "stores" : [ {
      "id" : 0,
      "name" : "모티브 카페 신촌점",
      "category" : "카페 티저트",
      "classification" : {
        "id" : 1,
        "type" : "CLASSIFICATION",
        "name" : "신촌",
        "latitude" : 33.33,
        "longitude" : 33.33
      },
      "subClassification" : {
        "id" : 1,
        "type" : "SUB_CLASSIFICATION",
        "name" : "신촌"
      },
      "activateStatus" : true,
      "address" : "주소",
      "addressDetail" : "상세주소",
      "thumbnail" : "썸네일",
      "umbrellaLocation" : "가게 앞",
      "businessHour" : "연중 무휴",
      "contactNumber" : "010-0000-0000",
      "instagramId" : "instagramId",
      "latitude" : 33.33,
      "longitude" : 33.33,
      "content" : "모티브 카페",
      "imageUrls" : [ {
        "id" : 1,
        "imageUrl" : "url"
      } ],
      "password" : "비밀번호",
      "businessHours" : [ {
        "date" : "MONDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "TUESDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "WEDNESDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "THURSDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "FRIDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "SATURDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      }, {
        "date" : "SUNDAY",
        "openAt" : "10:00",
        "closeAt" : "20:00"
      } ]
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_15"><a class="link" href="#_response_fields_15">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].category</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification.id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification.type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification.name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification.latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].classification.longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 경도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].subClassification</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Object</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].subClassification.id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].subClassification.type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].subClassification.name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].activateStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">활성화 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].address</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].addressDetail</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상세 주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].thumbnail</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">썸네일</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].umbrellaLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 위치</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].businessHour</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].contactNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">연락처</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].instagramId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">인스타그램 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">내용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].imageUrls</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이미지 URL 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].imageUrls[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이미지 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].imageUrls[].imageUrl</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">이미지 URL</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">비밀번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].businessHours</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].businessHours[].date</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 요일</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].businessHours[].openAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">오픈 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>stores[].businessHours[].closeAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">마감 시간</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_협업지점의_이미지_업로드"><a class="link" href="#_협업지점의_이미지_업로드">협업지점의 이미지 업로드</a></h3>
<div class="sect3">
<h4 id="_http_request_22"><a class="link" href="#_http_request_22">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight"><code data-lang="bash" class="language-bash hljs">$ http --multipart POST 'https://api.upbrella.co.kr/stores/1/images' \
    'image'@'filename-1.jpeg'</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Part</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>image</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업지점의 사진</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_협업지점의_이미지_삭제"><a class="link" href="#_협업지점의_이미지_삭제">협업지점의 이미지 삭제</a></h3>
<div class="sect3">
<h4 id="_http_request_23"><a class="link" href="#_http_request_23">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">DELETE /stores/images/1 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 7. /stores/images/{imageId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>imageId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 사진 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_관리자_페이지에서_새로운_협업_지점_등록"><a class="link" href="#_관리자_페이지에서_새로운_협업_지점_등록">관리자 페이지에서 새로운 협업 지점 등록</a></h3>
<div class="sect3">
<h4 id="_http_request_24"><a class="link" href="#_http_request_24">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /stores HTTP/1.1
Content-Type: application/json
Content-Length: 1040
Host: api.upbrella.co.kr

{
  "name" : "협업 지점명",
  "category" : "카테고리",
  "classificationId" : 1,
  "subClassificationId" : 2,
  "activateStatus" : true,
  "address" : "주소",
  "addressDetail" : "상세주소",
  "umbrellaLocation" : "우산 위치",
  "businessHour" : "영업 시간",
  "contactNumber" : "연락처",
  "instagramId" : "인스타그램 아이디",
  "latitude" : 33.33,
  "longitude" : 33.33,
  "content" : "내용",
  "password" : "비밀번호",
  "businessHours" : [ {
    "date" : "MONDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "TUESDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "WEDNESDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "THURSDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "FRIDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "SATURDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "SUNDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  } ]
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_6"><a class="link" href="#_request_fields_6">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>category</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>activateStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">활성화 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>address</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>addressDetail</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상세 주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 위치</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHour</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>contactNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">연락처</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>instagramId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">인스타그램 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">내용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">비밀번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].date</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 요일</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].openAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">오픈 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].closeAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">마감 시간</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_관리자_페이지에서_협업_지점_변경"><a class="link" href="#_관리자_페이지에서_협업_지점_변경">관리자 페이지에서 협업 지점 변경</a></h3>
<div class="sect3">
<h4 id="_http_request_25"><a class="link" href="#_http_request_25">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">PATCH /stores/1 HTTP/1.1
Content-Type: application/json
Content-Length: 1040
Host: api.upbrella.co.kr

{
  "name" : "협업 지점명",
  "category" : "카테고리",
  "classificationId" : 1,
  "subClassificationId" : 2,
  "activateStatus" : true,
  "address" : "주소",
  "addressDetail" : "상세주소",
  "umbrellaLocation" : "우산 위치",
  "businessHour" : "영업 시간",
  "contactNumber" : "연락처",
  "instagramId" : "인스타그램 아이디",
  "latitude" : 33.33,
  "longitude" : 33.33,
  "content" : "내용",
  "password" : "비밀번호",
  "businessHours" : [ {
    "date" : "MONDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "TUESDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "WEDNESDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "THURSDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "FRIDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "SATURDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  }, {
    "date" : "SUNDAY",
    "openAt" : "10:00",
    "closeAt" : "20:00"
  } ]
}</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 8. /stores/{storeId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect3">
<h4 id="_request_fields_7"><a class="link" href="#_request_fields_7">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점명</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>category</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">카테고리</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>activateStatus</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Boolean</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">활성화 여부</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>address</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>addressDetail</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">상세 주소</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>umbrellaLocation</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">우산 위치</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHour</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>contactNumber</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">연락처</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>instagramId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">인스타그램 아이디</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">경도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>content</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">내용</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>password</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">비밀번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].date</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">영업 요일</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].openAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">오픈 시간</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>businessHours[].closeAt</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">마감 시간</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_관리자_페이지에서_협업_지점_삭제"><a class="link" href="#_관리자_페이지에서_협업_지점_삭제">관리자 페이지에서 협업 지점 삭제</a></h3>
<div class="sect3">
<h4 id="_http_request_26"><a class="link" href="#_http_request_26">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">DELETE /stores/1 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 9. /stores/{storeId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>storeId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">협업 지점 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_대분류_추가"><a class="link" href="#_대분류_추가">대분류 추가</a></h3>
<div class="sect3">
<h4 id="_http_request_27"><a class="link" href="#_http_request_27">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /stores/classifications HTTP/1.1
Content-Type: application/json
Content-Length: 78
Host: api.upbrella.co.kr

{
  "name" : "대분류 이름",
  "latitude" : 33.33,
  "longitude" : 33.33
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_8"><a class="link" href="#_request_fields_8">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 경도</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_대분류_조회"><a class="link" href="#_대분류_조회">대분류 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_28"><a class="link" href="#_http_request_28">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores/classifications HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_17"><a class="link" href="#_http_response_17">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 280

{
  "status" : "success",
  "code" : 200,
  "message" : "대분류 전체 조회 성공",
  "data" : {
    "classifications" : [ {
      "id" : 1,
      "type" : "CLASSIFICATION",
      "name" : "대분류 이름",
      "latitude" : 33.33,
      "longitude" : 33.33
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_16"><a class="link" href="#_response_fields_16">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[].type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[].latitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 위도</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classifications[].longitude</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 경도</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_대분류_삭제"><a class="link" href="#_대분류_삭제">대분류 삭제</a></h3>
<div class="sect3">
<h4 id="_http_request_29"><a class="link" href="#_http_request_29">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">DELETE /stores/classifications/1 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 10. /stores/classifications/{classificationId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>classificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">대분류 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_소분류_추가"><a class="link" href="#_소분류_추가">소분류 추가</a></h3>
<div class="sect3">
<h4 id="_http_request_30"><a class="link" href="#_http_request_30">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">POST /stores/subClassifications HTTP/1.1
Content-Type: application/json
Content-Length: 33
Host: api.upbrella.co.kr

{
  "name" : "소분류 이름"
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_request_fields_9"><a class="link" href="#_request_fields_9">Request Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 이름</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_소분류_조회"><a class="link" href="#_소분류_조회">소분류 조회</a></h3>
<div class="sect3">
<h4 id="_http_request_31"><a class="link" href="#_http_request_31">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">GET /stores/subClassifications HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_http_response_18"><a class="link" href="#_http_response_18">HTTP Response</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 234

{
  "status" : "success",
  "code" : 200,
  "message" : "소분류 전체 조회 성공",
  "data" : {
    "subClassifications" : [ {
      "id" : 1,
      "type" : "SUB_CLASSIFICATION",
      "name" : "소분류 이름"
    } ]
  }
}</code></pre>
</div>
</div>
</div>
<div class="sect3">
<h4 id="_response_fields_17"><a class="link" href="#_response_fields_17">Response Fields</a></h4>
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Optional</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassifications[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 목록</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassifications[].id</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 고유번호</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassifications[].type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 타입</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassifications[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 이름</p></td>
</tr>
</tbody>
</table>
</div>
</div>
<div class="sect2">
<h3 id="_소분류_삭제"><a class="link" href="#_소분류_삭제">소분류 삭제</a></h3>
<div class="sect3">
<h4 id="_http_request_32"><a class="link" href="#_http_request_32">HTTP Request</a></h4>
<div class="listingblock">
<div class="content">
<pre class="highlightjs highlight nowrap"><code data-lang="http" class="language-http hljs">DELETE /stores/subClassifications/1 HTTP/1.1
Host: api.upbrella.co.kr</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 11. /stores/subClassifications/{subClassificationId}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>subClassificationId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">소분류 고유번호</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
</div>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/9.15.6/styles/github.min.css">
</body>
</html>