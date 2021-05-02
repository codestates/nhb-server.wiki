# Team Rules
### 기본 규칙
1. 점심먹고 30분 걷기 or 스트레칭
2. 18:00시 이후 개인적으로 태스크 진행시 줌에 들어와있기
3. 식사 시간 꼭 지키기 (12시)
4. 자리 비울 때 보고하기
5. 태스크 상태 보고하기 (17:00시, 자기 전)
6. 17:00시부터 팀원 코드 리뷰
7. 태스크를 끝낼 때 주석이 꼭 써져있어야 함
<br>

### Commit message 형식

* [동작]#[이슈번호]:[내용]
> 예시1: Add#11 : add login.js    
> 예시2: Fix#24 : fix typo in logout.js
<br>

### Issue 형식

```
[Client/Server/Database] 작업 내용을 작성해 주세요

**Assignee** : 작성자 본명

### ISSUE
- Group:  `server`, `sr`
- Type: `bug`, `feature`, `delete`, `fix`
- Detail: fix actions from client redux

### TODO
1. [ ] Job1

### Estimated time
> Pick one
### `0.5h`
### `1h`
### `1.5h`
### `2h`
### `2.5h`
### `3h`

```
<br>

### branch 이름 형식
* feature/#[이슈번호]-[기능이름]
> 예시1: feature/#11-login    
> 예시2: feature/#21-logout  
<br>

### 변수 이름
* camelCase
<br>

### 파일 이름
* 기본 - camelCase
* 리액트 컴포넌트 - PascalCase
* api url - lowercase
* Database
  - 테이블명 : plural
  - 칼럼명 : single
  - migrations : date_name
  - seefers : date_name
<br>

### 주석
* better comments 익스텐션
  - 설명 : //?
  - 할일 : //todo
  - 주의 : //!
<br>

### gitignore

```
.env
/node_modules
.pem

```
<br>

### lint & prettier
Lint 
```    
"eslint:recommended",
"plugin:@typescript-eslint/eslint-recommended",
"plugin:@typescript-eslint/recommended",
"plugin:@typescript-eslint/recommended-requiring-type-checking",
"plugin:prettier/recommended",
"prettier"
```
<br>
prettier 

```
  "printWidth": 80,		
  "tabWidth": 2,			
  "useTabs": false,		
  "semi": true,				
  "singleQuote": true,	
  "quoteProps": "consistent",	
  "trailingComma": "es5",		
  "bracketSpacing": true,	
  "arrowParens": "always",		
  "endOfLine": "lf"		
```
<br>


## Node Version
### V 14.16.0