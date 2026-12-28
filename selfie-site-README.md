# selfie.kbeautytmi.com 배포

> **이 폴더로 다시 배포하지 않는다 (2026-12-28 확인).**
> 실제 사이트가 이 폴더보다 최신이다. 오픈 알림 신청 칸과 `/api/notify` 함수가 추가되어 있는데 그 소스는 여기에 없다.
> 여기서 배포하면 신청 기능이 사라진다. 최신 소스를 이 폴더에 합친 뒤 이 문구를 지운다.

`selfie-site/` 폴더가 그대로 올라가는 정적 사이트다. 빌드 과정은 없다.

| 주소 | 파일 | 이름 |
|---|---|---|
| `/` | `selfie-site/index.html` | ThreeSelfies (영어) |
| `/ko/` | `selfie-site/ko/index.html` | 셀카사진관 (한국어) |

## 처음 한 번

kbeautytmi.com과 같은 Cloudflare 계정으로 로그인한 상태에서 저장소 루트에서 실행한다.

```bash
npx wrangler pages project create threeselfies --production-branch=main
npx wrangler pages deploy selfie-site --project-name=threeselfies --branch=main
```

그다음 Cloudflare 대시보드에서 Workers & Pages → threeselfies → Custom domains → Set up a custom domain 에
`selfie.kbeautytmi.com` 을 넣는다. 같은 계정의 도메인이라 DNS 레코드는 확인만 누르면 만들어진다.

기존 `kbeautytmi` 프로젝트와는 별개의 프로젝트다. `--project-name=kbeautytmi` 로 배포하지 않는다.

## 수정한 뒤

두 번째 명령만 다시 실행한다.

## 정한 것 (2026-12-28)

- 이름: 영어 ThreeSelfies, 한국어 셀카사진관
- 가격: 무료 / $1 / $10, 옵션 $1.99. 한국어도 달러로 표시
- 배경 6색 제공: 흰색, 회색, 하늘색, 연두색, 살구색, 진회색
- 완성 사진은 뾰루지, 잡티, 붉은기를 정리하고 점은 남긴다
- 주문 기능은 아직 없어서 가격표 버튼은 "Opening soon / 곧 열어요"로 표시한다
- 사진 속 인물은 모두 AI로 만든 가상 인물이다
- 상표(KIPRIS, USPTO)와 전용 도메인은 아직 확인하지 않았다
