# 개인정보처리방침 — 네이버 하나로 영업시간 동기화

시행일: 2026년 12월 30일 · 이전 이름: 네이버 구글 영업시간 동기화

"네이버 하나로 영업시간 동기화"(이하 "확장")는 가게 사장님이 네이버 스마트플레이스에 저장한 영업시간·휴무를, 같은 가게의 구글 비즈니스 프로필·카카오맵·티맵 정보에 맞춰 주는 브라우저 확장입니다. 네이버·구글·카카오·티맵과 관계없는 개인 도구입니다.

## 1. 읽고 저장하는 정보

아래 정보는 **사용자 브라우저 안(chrome.storage.local)에만** 저장합니다. 개발자에게 보내지 않습니다.

| 정보 | 어디서 | 왜 |
| --- | --- | --- |
| 가게 이름, 업체 번호, 영업시간·휴무, 소개 글 | 로그인한 네이버 스마트플레이스 | 다른 지도에 같은 영업시간을 채우고, 소개 글을 나란히 보여 주기 위해 |
| 가게 번호, 이름·주소, 영업시간, 설명 글 | 로그인한 구글 비즈니스 프로필 | 맞는 가게에 연결하고, 같은지 확인하기 위해 |
| 매장 번호, 이름·업종, 영업시간 (카카오맵을 켠 경우) | 로그인한 카카오비즈니스 | 맞는 매장에 연결하고, 같은지 확인하기 위해 |
| 장소 번호, 이름·주소, 영업시간 (티맵을 켠 경우) | 티맵 장소정보 제보 화면 | 맞는 장소에 수정 요청을 보내고, 반영됐는지 확인하기 위해 |
| 마지막으로 맞춘 값, 결과 기록(최근 50건), 설정 | 확장이 만듦 | 결과를 보여 주고, 같은 일을 되풀이하지 않기 위해 |

- 아이디와 비밀번호는 읽거나 저장하지 않습니다. 로그인은 각 사이트에서 사용자가 직접 합니다.
- 손님 정보와 결제 정보는 읽거나 저장하지 않습니다.
- 브라우저가 켜져 있으면 오전 7시부터 밤 10시까지 한 시간마다 네이버 영업시간이 바뀌었는지 확인합니다.

## 2. 다른 곳에 보내는 정보

확장은 사용자가 연결한 가게의 영업시간·휴무를 맞추려고, 사용자가 켠 사이트에만 정보를 보냅니다.

- **구글 비즈니스 프로필, 카카오비즈니스:** 영업시간과 휴무
- **티맵:** 가게를 찾기 위한 가게 이름, 수정 요청에 적는 영업시간과 휴무. 티맵 화면에 이미 적혀 있던 업체명·주소·전화번호 등도 바뀌지 않은 채 요청에 함께 들어갑니다.
- **네이버 소식 (사용자가 [공지 올리기]를 누른 경우):** 휴무 공지 글을 글쓰기 화면에 채웁니다. [등록]은 사용자가 직접 눌러야 올라갑니다.

이 밖에 다른 사람이나 회사에 정보를 주거나 팔지 않습니다. 광고와 분석 도구를 쓰지 않으며, 밖에서 코드를 불러와 실행하지 않습니다.

## 3. 선택 권한

카카오맵과 티맵 권한은 사용자가 켤 때만 묻습니다. 허용하지 않아도 다른 기능은 쓸 수 있습니다.

## 4. 보관 기간과 지우는 법

정보는 확장을 지울 때까지 사용자 브라우저에 남습니다. 브라우저의 확장 관리 화면에서 확장을 **삭제**하면 함께 지워집니다. 이미 구글·카카오맵·티맵에 저장하거나 보낸 영업시간은 각 사이트에 남습니다.

## 5. 문의

이 저장소의 [Issues](../../issues)에 남겨 주세요. 누구나 볼 수 있으니 전화번호 같은 개인정보는 적지 마세요.

## 6. 바뀐 기록

- 2026년 12월 30일: 카카오맵·티맵, 휴대폰에서 바꾼 영업시간 확인을 더함. 이름을 바꿈
- 2026년 12월 14일: 처음 만듦

---

## Privacy Policy (English summary)

This extension copies opening hours and closed days that a shop owner saved on Naver SmartPlace to the same shop's Google Business Profile, KakaoMap and TMAP listings. It is not affiliated with Naver, Google, Kakao or TMAP. Shop names, listing IDs, addresses, hours, descriptions, sync results and settings are stored only in the browser's local storage and are never sent to the developer. Opening hours are sent only to the sites the user has enabled; for TMAP, the shop name is used for search, and the listing details already shown on TMAP's form are submitted unchanged with the request. If the user asks for it, a closure notice is filled into Naver's news editor, and only the user can publish it. Kakao and TMAP access is optional and requested only when enabled. The extension does not read or store login credentials, customer data or payment data, uses no ads or analytics, sells no data, and runs no remote code. Uninstalling it deletes all locally stored data. Contact: this repository's Issues.
