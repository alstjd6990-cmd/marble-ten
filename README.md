# 구슬 텐 - 안드로이드 · iOS 앱 프로젝트 (Capacitor)

게임 화면은 `www/index.html` 한 파일이에요. 이 프로젝트가 그 파일을 안드로이드 앱으로 감싸요.

## 준비물 (PC)
1. Node.js (LTS 버전)
2. Android Studio (설치하면 Android SDK도 같이 설치돼요)
3. 테스트용 안드로이드 폰 + USB 케이블 (없으면 Android Studio 에뮬레이터)

## 실행 순서
1. 이 폴더에서 터미널을 열고 아래를 차례로 입력해요.
   npm install
   npx cap sync android
   npx cap open android
2. Android Studio가 열리면 Gradle 동기화가 끝날 때까지 기다려요 (처음엔 몇 분 걸려요).
3. 폰에서 설정 > 개발자 옵션 > USB 디버깅을 켜고 PC에 연결한 뒤, Android Studio 위쪽 초록색 실행(▶) 버튼을 눌러요.
4. 게임을 고치면 `www/index.html`을 수정한 뒤 `npx cap sync android`를 다시 실행해요.

## 출시 전에 꼭 할 일
- **패키지 이름 바꾸기**: 지금은 임시 이름(com.alstjd6990.marbleten)이에요. 구글 플레이에 올리면 바꿀 수 없으니, 본인 이름으로 정해서 바꿔야 해요.
- **아이콘**: Android Studio에서 app 폴더 우클릭 > New > Image Asset으로 만들어요. (직접 그린 새 아이콘만 쓰세요)
- **서명된 앱 번들(AAB) 만들기**: Build > Generate Signed App Bundle. 키 파일은 잃어버리면 업데이트를 못 하니 꼭 백업하세요.
- **구글 플레이 콘솔**: 개발자 등록비 25달러(1회). 개인 계정은 출시 전 비공개 테스트 요건이 있을 수 있으니 콘솔 안내를 확인하세요.
- **개인정보처리방침**: 광고를 넣으면 필수예요. 웹 주소로 올려둔 문서가 필요해요.
- **광고(AdMob)**: 출시 후 별도 단계로 연동해요.

## 아이폰(iOS) 버전
**Mac이 반드시 필요해요.** Windows PC에서는 아이폰 앱을 빌드할 수 없어요.

준비물: Mac, Xcode(앱스토어에서 무료), Apple Developer Program 가입(연 99달러, 앱스토어 출시용)

1. 이 폴더에서 `npm install` 후 `npx cap sync ios`
2. `npx cap open ios` 로 Xcode를 열어요.
3. Xcode 왼쪽에서 App을 선택하고 Signing & Capabilities에서 본인 Apple 계정(Team)을 고르고, Bundle Identifier를 본인 이름으로 바꿔요. (임시 이름: com.alstjd6990.marbleten)
4. 아이폰을 연결하고 ▶ 버튼으로 실행해 테스트해요. (무료 Apple 계정으로도 내 폰에서 테스트는 가능해요)
5. 출시: Product > Archive 후 App Store Connect에 업로드해요. 앱 이름, 스크린샷, 개인정보처리방침이 필요하고 심사를 거쳐요.

## 효과음과 진동
효과음은 게임 안에서 직접 만들어내는 소리라 별도 소리 파일이 없어요(저작권 걱정 없음). 진동은 안드로이드와 아이폰 모두 @capacitor/haptics 플러그인으로 동작해요. 효과음 켬/끔 버튼은 소리와 진동을 함께 켜고 꺼요.
