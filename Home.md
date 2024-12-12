# 프로젝트 위키

## 1. 개요
이 프로젝트는 프론트엔드와 API 서버 사이의 중간 계층(미들웨어) 역할을 수행하는 Spring Boot 기반의 백엔드 서버입니다

---

## 2. 주요 기능

### 2.1 카카오 로그인
- **사용 기술**: Oauth를 활용.
- **기능**
   - AuthCode로 Access Token을 발급받아 사용자 정보를 요청하여 정보를 받은 후 DB에 저장하고 로그인 처리(처음이면 회원가입까지)
- **관련 코드**: [auth.kakao]

### 2.2 향료 서비스
- **사용 기술**: Spring Boot를 이용한 REST API CRUD 구현, MySQL을 통한 향료 데이터 관리
- **기능**
  - 향료를 조회하고, 추가하고, 수정하고, 삭제할 수 있는 기능
- **관련 코드**: [object.spice]

### 2.3 향수 서비스
- **사용 기술**: Spring Boot를 이용한 REST API CRUD 구현, MySQL을 통한 향수 데이터 관리
- **기능**
  - 향수를 조회하고, 추가하고, 수정하고, 삭제할 수 있는 기능
- **관련 코드**: [object.perfume])

### 2.4 향수 추천 서비스
- **사용 기술**: MongoDB를 통한 향수 데이터, 추천 채팅 내용 관리 , REST API로 채팅 내역 생성 조회, s3로 이미지 저장
- **기능**
  - 채팅 데이터 생성 (POST)
    - 사용자 입력 텍스트, 이미지 처리
    - aiserver에서 넘어온 이미지 또는 사용자가 첨부 이미지 s3에 저장
    - 채팅 내역 mongodb에 저장
  - 채팅 내역 조회 (GET)
    - 회원 id 기반 채팅 내역 조회
- **관련 코드**: [chat]

### 2.5 향수 카드
- **사용 기술**: REST API로 향수 카드 생성 조회
- **기능**
  - mongoDB에 저장된 채팅내용 불러와서 카드생성 후 mysql에 저장
  - memberId로 채팅 내역 불러와서 조회
- **관련 코드**: [history]

---

## 3. 협업 과정

### 3.1 이슈 관리
- 체계적인 이슈 룰 설정 및 담당자 지정.
- `[FEAT]`, `[FIX]` 등 이슈 네이밍 체계를 통해 작업 목적 명확화.

### 3.2 형상 관리
- 리뷰어와 형상 관리자의 역할 분담.
- 풀리퀘스트 리뷰를 통해 코드 품질 보장 후 형상 관리자가 최종 머지.

---

## 4. 코드 파일 설명

### 4.1 auth.kakao
- **역할**: 로그인과 관련된 패키지.
- **주요 기능**
  - 사용자가 로그인하는 기능을 담당
- **관련 코드**: (java/com/banghyang/auth/kakao)

### 4.2 object.spice
- **역할**: 향료 관련 패키지
- **주요 기능**
  - 향료 조회, 추가, 수정, 삭제 기능
- **관련 코드**: (java/com/banghyang/object/spice)

### 4.3 object.perfume
- **역할**: 향수 관련 패키지
- **주요 기능**
  - 향수 조회, 추가, 수정, 삭제 기능
- **관련 코드**: (java/com/banghyang/object/perfume)

### 4.4 chat
- **역할**: ai 챗(향수추천기능) 관련 패키지
- **주요 기능**
  - 채팅 데이터 생성
    - 사용자 입력 텍스트, 이미지 처리
    - aiserver에서 넘어온 이미지 또는 사용자가 첨부 이미지 s3에 저장
   - 채팅 내역 mongodb에 저장
  - 채팅 내역 조회
    - 회원 id 기반 채팅 내역 조회

### 4.5 history
- **역할**: 히스토리 관련 패키지
- **주요 기능**
  - 채팅에서 카드 만들기 눌렀을때 히스토리 카드 생성
  - 히스토리에서 생성된 향수 카드 조회


---

## 5. 설정

### 5.1 application.yml 설정
`application.yml` 파일에 다음 설정을 합니다:
- `mysql 설정`
   - url,username, password, driver-class-name: com.mysql.cj.jdbc.Driver
- `mongoDB 설정`
  - uri
- `s3 설정`
  - access-key, secret-key, region, bucket
- `oauth 설정`
  - client-id, redirect-uri, client-secret, scope