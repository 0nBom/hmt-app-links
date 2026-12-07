# hmt-app-links

학생맞춤통합지원 앱 링크 도메인(GitHub Pages)이다. 웹에서 만든 앱 연결 QR(`https://<도메인>/app/connect#code=…`)을 휴대폰 카메라로 읽으면 앱이 바로 열리도록 OS에 알려 주는 파일과, 앱이 없을 때 보이는 안내 화면만 둔다.

| 파일 | 용도 |
|---|---|
| `.well-known/assetlinks.json` | Android App Links. 패키지 `kr.onbom.hmt` |
| `.well-known/apple-app-site-association` | iOS Universal Links. 번들 `kr.onbom.hmt`, 경로 `/app/connect` |
| `app/connect/index.html` | 앱이 열리지 않을 때 보이는 안내 화면 |
| `.nojekyll` | `.well-known` 폴더가 Pages에 올라가게 한다 |

## 배포 전에 채울 값

두 파일에 자리표시자가 있다. 채우기 전에는 앱이 열리지 않는다.

- `assetlinks.json`의 `REPLACE_WITH_APP_SIGNING_CERT_SHA256`: 스토어에 올리는 앱 서명 인증서의 SHA-256 지문(콜론 포함 대문자 hex). EAS 자격 증명 또는 Play Console의 앱 서명 키에서 확인한다. 개발·내부 배포 빌드의 키가 다르면 지문을 배열에 함께 넣는다.
- `apple-app-site-association`의 `REPLACE_WITH_TEAM_ID`: Apple Developer의 Team ID 10자리.

## 도메인 연결

1. 저장소 Settings → Pages에서 `main` 브랜치 루트를 배포하고 Custom domain에 앱 링크 도메인을 지정한 뒤 Enforce HTTPS를 켠다.
2. DNS에서 해당 서브도메인의 `CNAME`을 `0nbom.github.io`로 둔다.
3. 웹의 `NEXT_PUBLIC_APP_LINK_ORIGIN`에 같은 `https://<도메인>`을 넣는다.
4. 앱에는 Android `intent-filter`(autoVerify, 경로 `/app/connect`)와 iOS `associatedDomains`의 `applinks:<도메인>`을 추가한다.

## 확인

```bash
curl -sI https://<도메인>/.well-known/apple-app-site-association   # 200, 리다이렉트 없음, Content-Type 확인
curl -s  https://<도메인>/.well-known/assetlinks.json
```

`apple-app-site-association`은 확장자가 없어 Pages가 `application/octet-stream`으로 내려 줄 수 있다. iOS에서 연결되지 않으면 헤더를 지정할 수 있는 호스팅(Cloudflare Pages, Netlify)으로 옮긴다.
