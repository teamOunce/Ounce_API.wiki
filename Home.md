- 아직 api 수정중이라 서버에 안 띄워진 api가 있을 수도 있어요!
  - 혹시 서버통신 할거라면 서버에 띄워져 있는지 미리 물어봐주세욥

- request body에 ""로 되어있어도 모두 string type이 아닙니다.
  - 부가설명으로 data type을 해당 블락 아래에 설명을 달아놓겠습니다.

### 📱소셜로그인📱
|Method | Route | Info|
|-------|-------|-----|
|POST|/login/apple|[애플 로그인-서버통신 (아요 완료)]()|
|POST|/login/refresh|[애플 로그인 리프레쉬-서버통신 (아요 완료)]()|
|POST|/login/google|[구글 로그인 검증 (아요/안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%EA%B5%AC%EA%B8%80-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B2%80%EC%A6%9D)|
|POST|/login/kakao|[카카오 로그인 검증 (아요/안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%EC%B9%B4%EC%B9%B4%EC%98%A4-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B2%80%EC%A6%9D)|
|POST|/addInfo|[유저 추가정보와 첫 고양이 프로필 등록 (아요/안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94-%EC%9C%A0%EC%A0%80-%EC%B6%94%EA%B0%80%EC%A0%95%EB%B3%B4%EC%99%80-%EC%B2%AB-%EA%B3%A0%EC%96%91%EC%9D%B4-%ED%94%84%EB%A1%9C%ED%95%84-%EB%93%B1%EB%A1%9D)|
|GET|/getRefresh|[토큰 만료 시 리프레시 통신(아요 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%86%A0%ED%81%B0%EB%A7%8C%EB%A3%8C-%EC%8B%9C-%EB%A6%AC%ED%94%84%EB%A0%88%EC%8B%9C-%ED%86%B5%EC%8B%A0)|
|DELETE|/deleteUser|[회원 탈퇴](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%9A%8C%EC%9B%90%ED%83%88%ED%87%B4)

### 🐈메인🐈
|Method | Route | Info|
|-------|-------|-----|
|GET|/main|[메인화면 (안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94-%EB%A9%94%EC%9D%B8)|
|GET|/main/getList|[프로필 전환(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94-%ED%94%84%EB%A1%9C%ED%95%84-%EC%A0%84%ED%99%98)|
|POST|/main/addProfile|[고양이 프로필 등록](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94-%EA%B3%A0%EC%96%91%EC%9D%B4-%ED%94%84%EB%A1%9C%ED%95%84-%EB%93%B1%EB%A1%9D)|
|DELETE|/main/profile|[고양이 프로필 삭제](https://github.com/teamOunce/Ounce_API/wiki/✔-고양이-삭제)|

### ✍️리뷰✍️
|Method | Route | Info|
|-------|-------|-----|
|GET|/reviewList(?type=)(?manu=)(?tag=)|[리뷰리스트 + 필터링](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%EB%A6%AC%EB%B7%B0%EB%A6%AC%EC%8A%A4%ED%8A%B8---%ED%95%84%ED%84%B0%EB%A7%81)|
|GET|/myReviewInfo|[필터링 정보(바텀시트용)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%95%84%ED%84%B0%EB%A7%81-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0-(%EB%B0%94%ED%85%80%EC%8B%9C%ED%8A%B8%EC%9A%A9))
|GET|/review|[리뷰 상세 보기(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/✔-리뷰-상세)|
|POST|/review|[리뷰 등록(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/✔-리뷰-등록)|
|PUT|/review|[리뷰 수정](https://github.com/teamOunce/Ounce_API/wiki/✔-리뷰-수정)|
|DELETE|/review|[리뷰 삭제](https://github.com/teamOunce/Ounce_API/wiki/✔-리뷰-삭제)|

### 🥡제품🥡
|Method | Route | Info|
|-------|-------|-----|
|GET|/products|[제품 검색(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/✔-제품-검색)|
|POST|-|제품 등록|

### 📝태그📝
|Method | Route | Info|
|-------|-------|-----|
|GET|/tagList|[태그 리스트(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%83%9C%EA%B7%B8-%EB%A6%AC%EC%8A%A4%ED%8A%B8)|
|DELETE|/deleteTag|[태그 삭제(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%83%9C%EA%B7%B8-%EC%82%AD%EC%A0%9C)|
|POST|/addTag|[태그 추가(안드 완료)](https://github.com/teamOunce/Ounce_API/wiki/%E2%9C%94%ED%83%9C%EA%B7%B8-%EC%B6%94%EA%B0%80)

