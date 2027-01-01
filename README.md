<p align="center">
  <img src="docs/icon.png" width="160" alt="Pickple 앱 아이콘">
</p>

<h1 align="center">Pickple (픽플)</h1>

<p align="center"><b>살까 말까 고민되는 상품을 다른 사람의 투표로 결정하는 iOS 앱</b></p>

<p align="center">
  <a href="https://apps.apple.com/kr/app/id6810589501"><img src="https://toolbox.marketingtools.apple.com/api/badges/download-on-the-app-store/black/ko-kr?size=250x83" width="200" alt="App Store에서 다운로드"></a>
</p>

## 소개

Pickple은 고민되는 상품을 올리면 다른 사람들이 "사자"와 "말자"로 투표해 주는 앱입니다. 리뷰를 하나하나 찾아보는 대신, 친구에게 묻듯 가볍게 의견을 듣고 싶다는 생각에서 시작했습니다.

스위프(SWYP) 앱 6기에서 8명이 함께 만들었고, **대상**을 받았습니다. 이 저장소는 iOS 앱의 코드입니다.

| 기간 | 팀 구성 |
| --- | --- |
| 2026.08 - 2026.10 | PM 1, 디자이너 3, 백엔드 2, iOS 1, 안드로이드 1 |

## 주요 기능

### 투표 카드

<p>
  <img src="docs/home.jpg" width="31%" alt="상품 투표 카드가 쌓여 있는 홈 화면">
</p>

- 살지 말지 묻는 찬반 투표와 두 상품을 비교하는 A/B 투표를 탭으로 오갑니다.
- 카드를 오른쪽으로 넘기면 다음 상품, 왼쪽으로 넘기면 이전 상품을 봅니다.
- 투표하면 다른 사람들의 선택 비율을 보여줍니다.
- 홈에서 지금 인기 있는 투표와 포인트 상위 5명도 볼 수 있습니다.

### 커뮤니티

<p>
  <img src="docs/community.jpg" width="31%" alt="카테고리별 투표 글이 보이는 커뮤니티 화면">
</p>

- 패션/잡화, 전자제품, 뷰티, 생활용품, 기타로 나누어 글을 봅니다.
- 최신순이나 오래된 순으로 정렬합니다.
- 제목으로 글을 검색하고, 최근 검색어를 다시 눌러 찾습니다.

### 투표 게시글

<p>
  <img src="docs/detail.jpg" width="31%" alt="상품 사진, 가격, 투표 버튼이 있는 게시글 화면">
</p>

- 상품 사진, 가격, 구매 링크를 보고 투표합니다.
- 댓글로 의견을 나누고, 게시글마다 마음에 드는 댓글 하나를 "원픽"으로 고릅니다.
- 내가 쓴 글과 댓글은 수정하거나 삭제할 수 있습니다.

### 글쓰기

- 찬반, A/B, 일반 글 중에서 골라 작성합니다.
- 찬반은 사진을 3장까지, A/B는 상품마다 1장씩 올립니다.
- 카테고리와 상품 이름을 입력하고, 가격, 구매 링크, 설명은 필요할 때만 적습니다.

### 등급과 뱃지, 랭킹

<p>
  <img src="docs/grade.jpg" width="31%" alt="보유 포인트와 레벨별 조건이 있는 등급 화면">
</p>

- 활동으로 모은 포인트와 투표 횟수에 따라 5단계로 등급이 오릅니다.
- 누적 투표, 하루 투표, 연속 참여 미션을 달성해 뱃지 8종을 모읍니다.
- 전체 랭킹에서 내 순위를 확인합니다.

### 마이페이지

- 내가 올린 투표와 투표, 댓글, 작성글 기록을 모아 봅니다.
- 프로필 사진과 닉네임을 바꿉니다.

## 주의사항

- 로그인하지 않아도 둘러볼 수 있지만, 투표와 글쓰기, 댓글은 로그인이 필요합니다.
- 카카오와 Apple 계정으로 로그인할 수 있습니다.

## 개발 정보

| 구분 | 내용 |
| --- | --- |
| 지원 버전 | iOS 18.6 이상 |
| 화면 | SwiftUI, UIKit(카드 제스처) |
| 구조 | Clean Architecture, MVVM |
| 상태 관리 | Observation(`@Observable`) |
| 비동기 | Swift Concurrency |
| 로그인·저장 | 카카오 로그인, Apple 로그인, Keychain |
| 테스트 | XCTest, GitHub Actions |
| 외부 라이브러리 | KakaoSDK, Alamofire, Amplitude |

```
Pickple
├── Domain           # 데이터 모델, Repository 프로토콜
├── Data             # Repository 구현 (서버 연동, Mock)
├── Presentation     # 화면별 View와 ViewModel
│   └── DesignSystem # 공용 컴포넌트, 글자 스타일
└── Core             # 네트워크, 로그인, 화면 이동, 분석
PickpleTests         # 프로필 설정, 게시글 사진 테스트
```

화면은 `Domain`의 프로토콜만 알고, 서버와 통신하는 코드는 `Data`에 둡니다. 서버 API가 준비되기 전에는 Mock으로 화면을 먼저 만들고, 이후 서버 구현으로 바꿨습니다. 자세한 구조는 [ARCHITECTURE.md](ARCHITECTURE.md)에 있습니다.

### 실행 방법

1. [카카오 개발자](https://developers.kakao.com)와 [Amplitude](https://amplitude.com)에서 키를 발급받습니다.
2. `Pickple/Pickple/Config.xcconfig` 파일을 만들고 키를 넣습니다. 이 파일은 Git에 올라가지 않습니다.
   ```
   KAKAO_NATIVE_APP_KEY = 발급받은_키
   AMPLITUDE_API_KEY = 발급받은_키
   ```
3. `Pickple/Pickple.xcodeproj`를 열고 실행합니다.

## 안내

- [개인정보 처리방침](https://super-albatross-219.notion.site/PickPle-3c8eab9bfff480a5810deaa3a8d902f8)
- [이용약관](https://super-albatross-219.notion.site/PickPle-3c8eab9bfff480b1ad6ef0fe62c21b42)
