# photos 갤러리 (Android)

[photos-rs](https://github.com/aceh0725-code/photos-rs-docker) 자가 호스팅 사진 서버를 위한 안드로이드 갤러리 앱입니다. 서버에 있는 사진과 폰에 있는 사진을 함께 봅니다.

> 개인 프로젝트의 초기 버전입니다. 중요한 사진은 따로 백업해 두세요.

**English:** An Android gallery app for the self-hosted [photos-rs](https://github.com/aceh0725-code/photos-rs-docker) photo server. Early-stage personal project. This repository hosts the APK releases only, not the source code.

<!-- 스크린샷: 타임라인 / 크게 보기 / 지도 (본인 사진이 아닌 시연용 사진으로) -->

## 할 수 있는 것
- 타임라인 · 앨범 · 지도
- 폰 사진 백업: 앱을 내려도 올리기가 계속되고, 일시적인 실패는 자동으로 다시 시도
- 백업이 끝난 폰 사진을 골라 휴지통으로 보내 공간 확보
- 모션 포토·라이브 포토 재생, 대표 사진 바꾸기
- 지도: 사진 히트맵, 시간·나라·도시별 보기, 여행 경로
- 공유 링크, 업로드 요청 링크

## 필요한 것
- photos-rs 서버 (최신 버전 권장). 설치는 [서버 저장소](https://github.com/aceh0725-code/photos-rs-docker)를 보세요.
- Android 8.0 이상, 64비트(arm64) 기기

## 설치
1. [최신 릴리스](../../releases/latest)에서 `photos-gallery-<버전>.apk`를 받아 엽니다.
2. 처음 한 번은 "알 수 없는 앱 설치" 허용이 필요합니다.
3. 앱을 열고 내 서버 주소와 계정으로 로그인합니다.

서버를 인터넷에 직접 열기보다 Tailscale 같은 사설망으로 접속하는 것을 권합니다.

## 업데이트
앱을 켜거나 다시 화면으로 가져올 때마다 이 저장소의 최신 릴리스를 확인하고, 새 버전이 있으면 알려 줍니다. "업데이트"를 누르면 받아서 설치 화면을 엽니다. 설정 > 앱 정보 > 업데이트 확인으로 바로 확인할 수도 있습니다.

## 알아 둘 점
- 여행 경로의 장소 찾기는 입력한 검색어를 OpenStreetMap(Nominatim)으로 보냅니다.
- Synology Inc.와 관계가 없는 프로젝트입니다.
