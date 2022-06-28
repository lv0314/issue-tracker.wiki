## HTTP API 설계

#### OAUTH API
|http Method|URL| 역할 |
| -- | -- | -- |
| GET | /login/oauth/{provider}?code={Authorization Code} | 로그인 |
| GET | /refresh | 리프레쉬 토큰 검증 및 액세스 토큰 갱신 |

<br>

| provider | 요청 입력 값 |
| -- | -- |
| 깃헙 | github |
| 구글 | google|
| 네이버 | naver|

### 요청 예시

#### `GET {퍼블릭 IP 주소}:8080/login/oauth/{provider}?code={Authorization Code}`
```
// 응답 json
{
    "id": 1,
    "name": "Sunullo",
    "email": null,
    "imageUrl": "https://avatars.githubusercontent.com/u/59153422?v=4",
    "role": "GUEST",
    "tokenType": "Bearer",
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjU2MzgwMjU2LCJleHAiOjE2NTYzODAyNjZ9.vEmRTLOtHKkWQP6uDG2au8rdykGAiwujQsRJjukeRgo",
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJZJz1iXHUwMDEx77-977-9IiwiaWF0IjoxNjU2MzgwMjU2LCJleHAiOjE2NTYzODAyNjZ9.3i-EAUnoU2x6KBhlqFGPsPlcOSg587xOAuN5szHCGYs"
}
```

#### TODO `GET {퍼블릭 IP 주소}:8080/refresh`
```
// TODO 요청

// TODO 응답

```



## 요구사항

1. 로그인 후 이슈 목록 페이지
Get- 이슈 목록 페이지 불러오기: response) List{상태,제목,레이블,이슈번호,작성자,작성시간,마일스톤,담당자(해당값들이 없으면 안줘도 된다)} 
(열린이슈,닫힌이슈 개수도 전해주는게 좋을까?)

2. 새로운 이슈 작성
Post- 완료 버튼: request) 제목,코멘트{작성자id,작성자 이름,내용,첨부이미지 리소스,작성시간},List담당자,List레이블,List마일스톤

3. 이슈 상세 (해당 이슈 정보 가져오기)
Get- 불러오기: request) 이슈 id,여는자 id / response) 제목,List 코멘트{작성자id,작성자 이름,내용,첨부이미지 리소스,작성시간},List담당자,List레이블,List마일스톤,알림{열은사람 내용,당시 코멘트 개수 등)
Post- 코멘트 작성: request) 이슈 id, 코멘트{작성자id,작성자 이름,내용,첨부이미지 리소스},List담당자,List레이블,List마일스톤
Path- 제목 편집: request) 이슈 id, 이슈 제목

4. 레이블 목록
Get- 불러오기: response) List 레이블{이름,내용,색}, 마일스톤 개수
Path- 편집: request) 레이블 id, 레이블 이름, 레이블 내용, 배경색, 폰트색 / response) List 레이블{이름,내용,색}
Post- 추가: request) 레이블 id, 레이블 이름, 레이블 내용, 배경색, 폰트색 / response) List 레이블{이름,내용,색}
 
5. 마일스톤 목록
Get- 불러오기: response) List 마일스톤{제목,내용,완료일 일정}, 레이블 개수
Path- 편집: request) 마일스톤 id, 마일스톤 제목, 마일스톤 내용 / response) List 마일스톤{제목,내용,완료일 일정, 관련이슈들 상태}
Post- 추가: request) 마일스톤 id, 마일스톤 제목, 마일스톤 내용 / response) List 마일스톤{제목,내용,완료일 일정, 관련이슈들  상태}

## 연관관계 설계도
![image](https://user-images.githubusercontent.com/59153422/175990736-8afc8aa0-cb57-4801-9f76-d7a44896952a.png)
