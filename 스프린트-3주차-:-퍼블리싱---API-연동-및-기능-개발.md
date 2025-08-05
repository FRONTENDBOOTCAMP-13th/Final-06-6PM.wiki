# 📅7월 21일
<details>
<summary>회의록</summary>

<div markdown="1">

### 📝 회의 내용

- 회원정보 변경 관련 확인 필요 ⇒ 안될 경우 추가 개발중인 기능입니다로 alert처리 예정
- 오픈마켓 api 게시판 상세조회에서 댓글 조회되지 않는 이슈
- 데이터 폴더 세팅 → 라이언보드 참고
    - 브루노 addparam해서 날씨api 테스트 해본 결과 주소가 문제였음
- 피드백
    - 합치지말고 목록하나 후기하나 개별로 두번호출
    - 패런트id관련 찾아내기
    - 플랜아이디로 바꾸고 여행후기 리퀘스트 추가
    - 날짜별로 따로따로 만들어주기
- 피그마에 적힌거 기반으로 각자 맡은 역할 내일 오전 10시반까지 해보기
</div>

</details>

<details>
<summary>데일리 스크럼</summary>

<div markdown="1">

😺 서인

📝 어제 한 일

- brnuo 메서드 추가
- 캘린더 환경설정

🔥 오늘 할 일

- data.json 추가수정
- 캘린더 연결
- data폴더 재세팅


---

<aside>

🐻 선영

📝 어제 한 일

- 컴포넌트 관련 일부 재정리
- 페이지 경로 변경

🔥 오늘 할 일

- data폴더 재세팅
- 날씨 CORS에러 해결


</aside>

---

<aside>

🐶 아현

📝 어제 한 일

- DB data 실제 데이터로 수정하기

🔥 오늘 할 일

- 피드페이지 ViewItem 컴포넌트 스와이퍼 처리 ⇒ `Pagination` 으로 변경
    
    https://swiperjs.com/demos#pagination-custom
    
- 피그마 기능 추가 + DB 바탕으로 정리


</aside>

---

<aside>

🦁 형주


📝 어제 한 일

- api불러오기 해보았습니다.

🔥 오늘 할 일

- data폴더 재세팅
</aside>
</div>

---

</details>

# 📅7월 22일
<details>
<summary>데일리 스크럼</summary>

<div markdown="1">

😺 서인

📝 어제 한 일

- DB데이터 정리
- 달력 기능 적용

🔥 오늘 할 일

- 여행일정 페이지 연동


---

<aside>

🐻 선영

📝 어제 한 일

- 공공데이터 2차 출력  
⇒ 키워드 기반 검색 기능 구현 
⇒ 데이터 고유 코드 기반으로 장소 상세 조회

🔥 오늘 할 일

- 회원가입 페이지 설정
- 로그인 기능 구현


</aside>

---

<aside>

🐶 아현

📝 어제 한 일

- 스와이퍼 기능 추가
- 피그마 추가 정리

🔥 오늘 할 일

<aside>

- 피그마 그만
    - 피그마 피드 / 후기 기능 추가된 부분 디자인
        - 뭔가 생각은 나는데 그림으로 안그려지는중…ㅠㅠ 오늘내로 해결해보겠습니다!!!
    - 피그마 DB 바탕으로 내용 정리 (계속 진행중! 틈나면~) + DB data추가수정필요..!!
        - data.js 데이터 줄이면서 현재는 회원이 총 3명으로 계획/후기가 각각 하나씩 나오는데 보이는건 회원 한명 기준으로 잡아야하니까 괜찮으시다면 조금 더 수정해서 pr 올려보겠습니다!
        - 예를들어, 로그인 된 회원을 선영님을 기준으로 잡으면 현재 DB에는 이미 다녀온 여행 [전주 3박 4일] 일정/후기가 하나밖에 없어서 서울(서인님), 울산(저) 계획이 뜰 수 없음. 따라서 관련 부분 수정해야함!
</aside>

- 404page만들기 (화)
- 이미지 첨부 관련 알아오기 (수)
    - 프로필 이미지나 후기에 넣는 이미지 첨부 맞을까요?! 다른건 api 연동일테니까…
    - 아래는 예시코드일뿐 답이아님 ㅠㅠㅠㅠ
        
        ⇒ 보조강사님 또는 용샘 도움이 필요할 것 같습니다. 
        
    
    ```jsx
        import React, { useState } from 'react';
        
        function ImageUploadForm() {
          const [previewImage, setPreviewImage] = useState(null);
        
          const handleImageUpload = (event) => {
            const file = event.target.files[0];
            if (file) {
              const reader = new FileReader();
              reader.onloadend = () => {
                setPreviewImage(reader.result);
              };
              reader.readAsDataURL(file);
            }
          };
        
          return (
            <div>
              <input type="file" accept="image/*" onChange={handleImageUpload} />
              {previewImage && (
                <img src={previewImage} alt="미리보기" style={{ maxWidth: '200px' }} />
              )}
            </div>
          );
        }
        
        export default ImageUploadForm;
    ```
    


</aside>

---

<aside>

🦁 형주

📝 어제 한 일

- API 연동 테스트

🔥 오늘 할 일

- 지도만들기(목요일까지)
</aside>
</div>

---

</details>

# 📅7월 23일
<details>
<summary>데일리 스크럼</summary>

<div markdown="1">

😺 서인

📝 어제 한 일

- 여행 일정 페이지 장소
    - 검색 필터링 기능 추가
    - 사진 넣기
- 여행 일정 페이지 멀티 → 싱글페이지 스텝플로우로 변경
- 여행 일정 페이지 장소, 날짜 폼 분리

🔥 오늘 할 일 

https://github.com/FRONTENDBOOTCAMP-13th/Final-06-6PM/issues/148

- 여행 일정 만들기 장소 관련 추가 의논 필요ㅠ…ㅠ.ㅠㅠ.ㅠ.ㅠㅠㅠ
- 여행 일정 만들기 장소 필터링에 시 추가
- 여행 일정 만들기 장소 ⇒  API 검색 연동


---

<aside>

🐻 선영

📝 어제 한 일

- 회원가입 기능 구현
- 로그인 기능 구현
    - 회원 로그인 상태값에 따른 페이지 접근 제한 ⇒ 추가 제한 필요
        1. Navbar 클릭 시 제한 완료
        2. Mypage 접근 제한 완료
- 회원 관련 Zustand/persist 활용 스토리지 저장 구현
    
    ⇒ 회원 관련 데이터 연동, 마이페이지 데이터 조회
    
- 서버 함수 관련 폴더 재 구조화처리 완료
    - 서버액션
    - 서버함수

🔥 오늘 할 일

- 추가 리팩토링 작업
- user기준 여행 일정 조회 
⇒ 여행일정과 이어진 여행 후기 등록 기


</aside>

---

<aside>

🐶 아현

📝 어제 한 일

- 404페이지 제작

🔥 오늘 할 일

- 이미지 첨부 관련 업무 삭제 🔥
- 데이터 조회(모든데이터조회⇒ reviewAll/reviewDaily/reviewPlace 각 함수 생성)

https://github.com/FRONTENDBOOTCAMP-13th/Final-06-6PM/issues/147


</aside>

---

<aside>

🦁 형주

📝 어제 한 일

- 시/도 단위 지도 만들기
- polygon 좌표로 시/군/구 단위 세분화하기 - 실패
- import 방식으로 좌표 불러와서 시/군/구 단위 세분화하기 - 실패

🔥 오늘 할 일

- 지도 만들기

https://github.com/FRONTENDBOOTCAMP-13th/Final-06-6PM/issues/138

</aside>
</div>

---

</details>

# 📅7월 24일
<details>
<summary>데일리 스크럼</summary>

<div markdown="1">

😺 서인

📝 어제 한 일

- 여행계획 생성 1차 제작
    - post 등록
    - post 로그인상태 확인

🔥 오늘 할 일

- user 연결
- 여행일정 검색페이지 공공api 연결
- 댓글 post…


---

<aside>

🐻 선영

📝 어제 한 일

- Bruno관련 세팅 재조정
- 마이페이지 Edit 관련 배포 이슈 처리
- 컴포넌트-Dayitem 조건분기처리
- 컴포넌트-Navbar 링크연결 수정
- Review/new 페이지 사용자 조건에 맞는 여행일정조회함수 추가
- Review/dday dday계산 함수 추가

🔥 오늘 할 일

- 여행일정조회함수를 활용한 마이페이지 여행일정조회 데이터 조회
- 리뷰 추가 관련 로직 구현
- 추가 리팩토링 사항 확인


</aside>

---

<aside>

🐶 아현

📝 어제 한 일

- 피드페이지 후기 조회 1차… 공부하기!!!

🔥 오늘 할 일

- 피드페이지 후기 조회 2차
    - 화면에 데이터 불러오는 것까지 성공, 다만 일부 데이터가 안맞게 불러와지고 발생한 오류들 때문에 이 부분 확인 후 수정 진행 예정
    - 사진도 원래 db에 연결이 안되어있어서 같이 안불러와지고 있어서 이부분 더미데이터에 있던 사진으로 우선 연결 시도해보려고 함
    - 버튼클릭에 따른 필터링 => 최신순/오래된 순 정렬 하는 것 시도 !


</aside>

---

<aside>

🦁 형주

📝 어제 한 일 

- 지도 클릭가능하게 하고 이미지 넣는 방식 구현

🔥 오늘 할 일

- https://github.com/FRONTENDBOOTCAMP-13th/Final-06-6PM/issues/156

</aside>
</div>

---

</details>

# 📅7월 25일
<details>
<summary>데일리 스크럼</summary>

<div markdown="1">

😺 서인

📝 어제 한 일

- 공공데이터 api 연동

🔥 오늘 할 일

- 버튼 ⇒ 태그아이템 변경보다는 버튼xs사이즈 추가✅
    - 태그아이템 크기 기반으로 버튼 크기 설정 필요
- 버튼 활성화 CSS표시 필요✅
- 전체버튼 기능 구현 가능 시 요청✅
- 담기 : 배열에 저장해서?! 추가삭제했다가? ㅠ 한번에 보내기
    - 이름 선택 또는 박스 선택 시 모달창 뜨게

---

<aside>

🐻 선영

📝 어제 한 일

- 브루노 여행후기 관련 데이터 세팅 조정
- 배포관련오류처리
    - 테스트용 컴포넌트 페이지 내 props오류 ⇒ 주석처리 ⇒ 이후 폴더 삭제할 예정
    - `SearchRegion` 관련 컴포넌트 연결 오류 재조정
    - 로그인폼 `useSearchParams` 관련 오류 ⇒ 주석처리 ⇒ 이후 Suspense활용 확인필요 @선영 박
- 날씨API 컴포넌트 분리 및 서버 연동 재확인
- 리뷰 등록 폼
    - 이미지 배열 등록 기능 구현
    - 폼 태그 입력 기능 구현

🔥 오늘 할 일

- 리뷰 등록 폼 포스트 기능 구현 ⇒ ReveiwAll/ReviewPlace/ReviewDaily
    - 추가적으로 각 리뷰에서 일정별 조회도 구현되어야함
- 추가 리팩토링 요소 확인 필요

</aside>

---

<aside>

🐶 아현

📝 어제 한 일

- 피드페이지 후기 조회
    - 필터링 포함 조회 가능하도록 (전체/전체리뷰/일별리뷰/장소별리뷰)

🔥 오늘 할 일

- 인트로 로딩페이지 만들기(앱에 처음 진입했을때 딱 한번 보여주는 인트로 로딩페이지)
    - layout.tsx 에서 기존에 있던 코드 유지한채 기능만 추가 작업 진행중
- 피드페이지 후기 조회
    - 수정한 data.js 기준으로 변경된 태그/장소/날짜//별점/사진 등 안맞는 부분들 세부 조정
    - 아이템 눌렀을때 상세페이지까지 데이터 연동.. + 댓글

🙌 도움이 필요한 부분

- **도움은 아니고** 공부하면서 인트로페이지 만들다보니 생각보다 시간소요가 많이 되고 있어서(ㅠㅠ) 주말까지 피드페이지 완성….. 해보기가 목표!! 파이팅!!
- 로고 나중에 svg로 바꾸면 좋을 것 같아요! 지금은 png라 많이 깨지는 느낌..!
- 최신순/오래된순 주석으로 변경
</aside>

<aside>

🦁 형주

📝 어제 한 일

- 지도 이미지 기능 구현 시도

🔥 오늘 할 일

- 지도 이미지 기능 구현
</aside>
</div>

---

</details>
