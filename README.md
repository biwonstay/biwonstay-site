# biwonstay.com — 비원스테이 공식 홈페이지 + 게스트 가이드

`비원스테이(BIWON STAY)`의 공식 홈페이지와 투숙객용 4개 언어 가이드를 한 묶음으로 만든 정적 사이트입니다.
빌드 단계 없이 파일만 올리면 그대로 동작합니다.

## 구성

```
biwonstay-site/
├── index.html            공식 홈페이지 (KR / EN / 中文 / 日本語)
├── assets/               홈페이지 사진 (사진작가 편집본에서 추출) + favicon + og.jpg
├── guide/
│   ├── index.html         게스트 가이드 (4개 언어, 체크인·가전·위치·문의)
│   └── assets/            가이드 사진·QR
├── CNAME                 biwonstay.com
├── robots.txt
├── sitemap.xml
└── .nojekyll
```

## 미리 보기

폴더째 열어도 되지만, 주소 이동이 정확히 동작하도록 로컬 서버로 여는 것을 권합니다.

```bash
cd biwonstay-site
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080/
```

`index.html`을 더블클릭해도 홈페이지는 보입니다. 게스트 가이드는 `guide/index.html`로 연결됩니다.

## GitHub Pages 배포

1. 새 저장소(예: `biwonstay-site`)를 만들고 이 폴더의 내용을 그대로 올립니다.
2. 저장소 → Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `/ (root)`.
3. `CNAME` 파일이 `biwonstay.com`으로 들어 있으므로 Custom domain에 자동으로 잡힙니다.
   (Pages 설정의 Custom domain 칸에 `biwonstay.com`을 직접 넣어도 됩니다. `Enforce HTTPS`를 켜세요.)
4. 도메인 DNS(가비아 등)에서 아래를 설정합니다.
   - `A` 레코드 (`@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` 레코드 (`www`): `<깃허브아이디>.github.io`
   - DNS 반영과 인증서 발급에 보통 10분~24시간이 걸립니다.

## 고칠 때

- **사진 교체**: `assets/`의 파일 이름을 유지한 채 같은 비율(가로 3:2)로 바꾸면 됩니다.
  원본은 `biwonstay-photos/catalog_pro.json`의 작가 편집본이며, `work/build_site_assets.py`가
  카탈로그 ID → 웹용 파일 변환을 담당합니다. 카탈로그에서 다른 컷으로 바꾸려면 그 스크립트의
  `PLAN` 표에서 ID만 고치고 다시 실행하세요.
- **문구 수정**: `index.html` 아래쪽 `<script>`의 `I18N` 객체에 4개 언어가 모여 있습니다.
  같은 키를 4개 언어 모두 채워야 하며, HTML 본문의 글자는 언어 전환 전 기본값입니다.
- **언어**: 방문자가 고른 언어는 `localStorage`의 `biwon_lang`에 저장되어 홈페이지와 가이드가 함께 따라갑니다.

## 안내

- 예약: 에어비앤비·부킹닷컴 리스팅 오픈 전이라 "준비 중" 버튼으로 두었습니다.
  리스팅 URL이 나오면 `.res-card`의 `aria-disabled`를 지우고 `href`를 넣으면 됩니다.
- 문의: 전화 상담은 받지 않으므로 사이트 어디에도 `tel:` 링크를 두지 않았습니다.
  문자 링크(`sms:+821024503558`)만 사용합니다.
- 사업자 정보: 에스엘원 주식회사 · 364-88-03646 (푸터에 표기).
