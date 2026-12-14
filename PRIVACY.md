# 개인정보처리방침 — 네이버 구글 영업시간 동기화

시행일: 2026년 12월 14일

"네이버 구글 영업시간 동기화"(이하 "확장")는 가게 사장님이 네이버 스마트플레이스에 저장한 영업시간·휴무를, 같은 사장님이 관리하는 구글 비즈니스 프로필 수정 화면에 맞춰 채워 주는 브라우저 확장입니다. 네이버·구글과 관계없는 개인 도구입니다.

## 1. 모으는 정보와 쓰는 곳

확장은 아래 정보를 **사장님 PC의 브라우저 안(chrome.storage.local)에만** 저장합니다. 개발자나 다른 서버로 보내지 않습니다.

| 정보 | 어디서 | 왜 |
| --- | --- | --- |
| 가게 이름, 네이버 업체 번호, 영업시간·휴무 | 사장님이 로그인한 네이버 스마트플레이스 화면 | 구글에 같은 값을 채우기 위해 |
| 구글 비즈니스 프로필 번호, 가게 이름·주소 | 사장님이 로그인한 구글 비즈니스 프로필 화면 | 어느 구글 가게에 맞출지 연결하기 위해 |
| 마지막으로 맞춘 값, 맞춘 결과와 기록(최근 50건) | 확장이 만듦 | 하루 한 번 구글이 달라졌는지 살피고 결과를 보여 주기 위해 |
| 설정(자동 저장, 휴무 공지 묻기 등) | 사장님이 고름 | 기능을 켜고 끄기 위해 |

- 확장은 사장님이 네이버 화면을 열었을 때만 네이버 값을 읽습니다.
- 이름·전화번호·이메일 같은 개인 정보, 손님 정보, 결제 정보, 비밀번호는 읽거나 저장하지 않습니다.
- 확장은 밖에서 코드를 불러와 실행하지 않습니다.

## 2. 다른 곳에 주는 정보

없습니다. 확장은 정보를 팔거나 다른 사람·회사에 넘기지 않으며, 광고나 분석 도구를 쓰지 않습니다. 확장이 접속하는 곳은 사장님이 이미 로그인해 쓰는 네이버 스마트플레이스(new.smartplace.naver.com)와 구글 비즈니스 프로필(www.google.com/local/business, business.google.com)뿐입니다.

## 3. 보관 기간과 지우는 법

정보는 확장을 지울 때까지 사장님 브라우저에 남습니다. 브라우저의 확장 관리 화면에서 확장을 **삭제**하면 저장된 정보도 모두 지워집니다.

## 4. 문의

이 저장소의 [Issues](../../issues)에 남겨 주세요.

## 5. 바뀔 때

이 방침이 바뀌면 이 페이지에 바뀐 날짜와 내용을 적습니다.

---

## Privacy Policy (English summary)

This extension copies opening hours and closed days that a shop owner saved on Naver SmartPlace into the same owner's Google Business Profile edit page. It is not affiliated with Naver or Google. All data (shop names, Naver/Google profile IDs, hours, closed days, sync results, settings) is stored only in the browser's local storage and is never sent to the developer or any third party. It does not collect personal, customer, payment or credential data, uses no analytics or ads, and runs no remote code. Uninstalling the extension deletes all stored data. Contact: this repository's Issues.
