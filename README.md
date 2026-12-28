# 날씨 레이더 (Android APK)

실시간 기상 레이더와 동네 날씨를 한 화면에서 보는 안드로이드 앱입니다.
`실시간 날씨 레이더` 미니앱을 휴대폰에 따로 설치할 수 있게 만든 독립 실행 버전입니다.

## 바로 내려받기

- 최신 APK: <https://github.com/pillyeon/weather-radar-apk/releases/latest/download/weather-radar-v1.1.0.apk>
- v1.1.0 릴리스 페이지: <https://github.com/pillyeon/weather-radar-apk/releases/tag/v1.1.0>

## 휴대폰에 설치하기

1. 휴대폰(안드로이드 7.0 이상)에서 위 APK 링크를 눌러 `weather-radar-v1.1.0.apk` 파일을 내려받습니다.
2. 내려받은 파일을 열면 "출처를 알 수 없는 앱 설치" 안내가 나옵니다.
   - **설정 → 보안 → 출처를 알 수 없는 앱 설치**(또는 앱별 설치 권한)에서 Chrome(또는 파일 앱)의 설치 허용을 켜 주세요.
3. **설치**를 누르면 끝입니다. 홈 화면이나 앱 목록에 **날씨 레이더** 아이콘이 생깁니다.
4. 재생 중 "Play 프로텍트" 경고가 뜨면 **무시하고 설치**를 선택하면 됩니다(서명이 디버그 키로 되어 있어서 나오는 안내입니다).

## 주요 기능

- **기상 레이더**: RainViewer 레이더 최근 2시간(10분 간격, 최대 13프레임)을 재생/일시정지하고 시간 막대로 돌려 볼 수 있습니다.
- **지역 빠른 이동**: 상단 알약 칩에서 전국 · 일산 · 속초 · 영천 · 경산 · 대구 (지도를 끌어 이동하고 두 손가락으로 확대/축소, +/− 버튼도 가능).
- **플로팅 지도 시트 (v1.1.0)**: 둥근 지도 카드 위에 제목·실시간 알약·지역 칩, 아래에 떠 있는 시트(재생·시간 막대·지점별 날씨 카드).
- **하단 시트 접기/펼치기**: 손잡이 막대를 아래로 끌거나 탭하면 시트가 내려가 지도를 넓게 볼 수 있습니다.
- **일산 3개 지점**: 일산서구 → 일산동 → 일산동구 핀/탭으로 지점을 바꿔 볼 수 있고, 일산은 3개 지점 핀이 지도에 함께 표시됩니다.
- **6개 항목 상세**: 현재기온 · 체감 · 습도 · 풍속 · 강수확률 · 미세먼지, 그리고 다음 비/눈 예보.
- **강수 강도 범례**: 3 · 15 · 30 · 50 · 72 mm/h.

## 데이터 출처

- 레이더: [RainViewer](https://www.rainviewer.com/)
- 기본 지도: [OpenStreetMap](https://www.openstreetmap.org/copyright) (앱에 미리 구워 넣은 이미지, 지도 타일 요청 없음)
- 날씨·대기질: [Open-Meteo](https://open-meteo.com/) (API 키 없이 HTTPS로 직접 조회)

앱을 열면 인터넷에서 레이더와 날씨만 받아 오고, 나머지 화면은 모두 앱 안에 들어 있습니다.

## 직접 빌드하기

- 수동 실행: 저장소의 **Actions** 탭 → **Build APK** → **Run workflow**.
- `main` 브랜치에 푸시하면 **Build APK**가 자동으로 돌고, 성공하면 `v1.1.0` 릴리스에 APK가 붙습니다.
  (워크플로 파일 `.github/workflows/build-apk.yml`이 저장소에 들어 있어야 동작합니다. 현재 릴리스의 APK는 같은 소스로 로컬에서 `gradle :app:assembleDebug`로 빌드한 것입니다.)

| 항목 | 값 |
| --- | --- |
| 애플리케이션 ID | `com.pillyeon.weatherradar` |
| 버전 | 1.1.0 (versionCode 3) |
| 최소 Android | 7.0 (API 24) |
| 대상 Android | 15 (API 35) |
| 빌드 도구 | AGP 8.7.3 · Gradle 8.9 · JDK 17 · compileSdk 35 |

## 프로젝트 구조

```
app/src/main/
  AndroidManifest.xml
  java/com/pillyeon/weatherradar/MainActivity.java   # WebView 한 장으로 assets/index.html 로드
  assets/index.html                                  # 독립 실행용 화면 (React/백엔드 없음)
  assets/base-korea.webp, base-ilsan.webp, base-sokcho.webp,
         base-yeongcheon.webp, base-daegu.webp        # 번들 기본 지도
  res/mipmap-*/ic_launcher.png (+ ic_launcher_foreground.png)  # 하늘색 구름·레이더 아이콘
.github/workflows/build-apk.yml                      # APK 빌드 + 아티팩트 + GitHub Release
```
