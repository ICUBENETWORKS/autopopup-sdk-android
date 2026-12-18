# AutoPopup SDK for Android (POPCON SDK)

POPCON SDK(AutoPopup SDK)의 **배포 전용 저장소**입니다.

## 연동 가이드

전체 연동 방법은 **[POPCON SDK 연동 가이드](docs/README.md)** 를 참고하세요.

- [1. 연동 준비](docs/getting-started/quick-start.md)
- [2. SDK 설치와 초기화](docs/integrate/install-and-init.md)
- [3. 팝콘메시지 수신 설정](docs/integrate/README.md)
- [7. 문제 해결](docs/troubleshooting.md)
- [8. API 레퍼런스](docs/reference/api.md)
- [9. 릴리스 노트](docs/reference/release-notes.md)

## 설치

### 1. 저장소 추가 (`settings.gradle`)

별도 계정이나 토큰 없이 받을 수 있습니다.

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://icubenetworks.github.io/autopopup-sdk-android/maven' }
    }
}
```

### 2. 의존성 추가 (`app/build.gradle`)

```groovy
dependencies {
    implementation 'com.icubeon:autopopup-sdk:1.2.0'
}
```

SDK가 사용하는 라이브러리는 함께 설치되므로 따로 선언하지 않아도 됩니다.

## 버전
| 버전 | 주요 변경 |
|---|---|
| 1.2.0 | 메시지 유효기간이 지나면 아이콘·카드 자동 닫힘, 전체화면 앱을 쓰는 중에는 알림으로 표시, 가로 화면에서 화면을 돌리지 않고 아이콘 표시, 아이콘 크기 100dp |
| 1.1.3 | 알림 아이콘 지정(매니페스트 meta-data)·발신자 이미지, 여러 메시지를 같은 자리에 쌓아 표시·위치 기억, 화면 아래 광고·광고 카드 AD 배지, 광고는 메시지에 있을 때만 표시, 오류 코드 3105를 3108로 통합 |
| 1.1.1 | 알림 탭 시 카드 메시지면 다이얼로그·그 외 링크 열기, 외부 앱의 팝업 실행 차단, 릴리스 로그 민감정보 제거 |
| 1.1.0 | 토큰 없이 받는 배포 저장소, 광고 스플래시 전체화면, 메시지 광고 정보(스플래시·배너) 수신 |
| 1.0.8 | 기기 식별자(광고 ID / 서비스 식별자) 등록 전송, 아이콘 닫기 버튼, 아이콘·배너 최초 탭 시 앱 실행, 다른 앱 위에 표시 권한이 없을 때 알림으로 표시 |

자세한 내용은 [릴리스 노트](docs/reference/release-notes.md)를 참고하세요.

## 문의

[popcon@popcon.biz](mailto:popcon@popcon.biz)
