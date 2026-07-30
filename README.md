# ampcalc

현장에서 폰으로 쓰는 전류·케이블 계산기.
빌드 과정 없는 정적 PWA. 첫 접속 후 오프라인 동작.

```
[A] 전류 환산    W ↔ 220V 1φ ↔ 380V 3φ 세 칸 양방향
[B] 케이블 SQ    부하 목록 → 전류 → 차단기 → 굵기 비교
```

## 파일

```
index.html              앱 전체
manifest.json           홈 화면 설치 정보
sw.js                   오프라인 캐시
icon-192.png            홈 화면 아이콘
icon-512.png            스플래시
icon-512-maskable.png   안드로이드 적응형
```

## 배포

1. GitHub 새 레포 루트에 위 6개 파일 업로드
2. vercel.com → Add New → Project → 레포 선택
3. Framework Preset `Other`, Build Command와 Output Directory는 공란
4. Deploy

## 설치

배포 주소를 폰 브라우저로 연 뒤,

```
Android Chrome   메뉴 → 앱 설치
iOS Safari       공유 → 홈 화면에 추가
```

첫 실행 때 캐시되며 이후 네트워크 없이 열립니다.
현장 들어가기 전에 한 번 열어 두십시오.

## 수정 후 재배포

서비스 워커가 이전 파일을 붙들고 있으므로 `sw.js` 첫 줄을 올려야 합니다.

```js
const VERSION = 'v4';   // v3 → v4
```

## 계산 근거

**전류 환산**

```
1P2W 220V    I = W ÷ (220 × pf)
3P 380V      I = W ÷ (√3 × 380 × pf)
```

**전압강하** — 내선규정

```
e = K × L × I ÷ (1000 × A)
K = 35.6   단상 2선식
K = 17.8   3상 4선식 상–중성선 간
허용치 KEC 232.3.9 · 조명 3% / 기타 5%
```

**부하율**

```
전류  In ÷ (Iz × k) × 100
강하  실제강하 ÷ 허용강하 × 100
둘 중 하나라도 100% 초과 → [x]
```

**굵기 채택**

전압강하 조건과 허용전류 조건을 각각 만족하는 최소 굵기 중 굵은 쪽.
보호협조 `IB ≤ In ≤ Iz`.

허용전류표는 PVC 절연 다심 케이블·기중 포설·30℃ 기준 개략치입니다.
최종 확정은 제조사 허용전류표로 검증하십시오.
설계 참고용이며, 시공은 전기공사업 면허 보유자의 확인을 받으십시오.

## 디자인

`DESIGN-opencode_ai.md` 토큰을 in-product TUI 해석으로 적용.

```
surface-dark          #201d1d   페이지 전면
surface-dark-elevated #302c2c   입력 블록
on-dark               #fdfcfc   본문 · 설계값
mute / stone          #9a9898 / #6e6e73
hairline              rgba(253,252,252,.12)
radius                컨테이너 0px · 인터랙티브 4px
그림자                0개
아이콘                없음. [+] [-] [x] [>] 브래킷만
타이포                JetBrains Mono + Nanum Gothic Coding
                      (Berkeley Mono 대체, 문서 권장안)
```

색 배정

```
accent  #007aff   A모드 W · 전류 Ib · 차단기 In · 채택 굵기
                  선택된 탭/세그먼트 · 마커 [>]
success #30d158   A모드 220V 1φ · 사용중 토글 [x] · 부하율 ≤80%
warning #ff9f0a   A모드 380V 3φ · 부하율 80~100%
danger  #ff3b30   부하율 >100% · 마커 [x] · 95SQ 초과
mute              실부하 등 참고값
```

모션

```
커서 점멸    ampcalc_ 1.06s
값 플래시    파생값 변경 시 170ms
탭 전환      130ms 페이드 + 4px
막대 채움    260ms — 채택 굵기가 바뀔 때만 재생
버튼 press   80ms
펼침/접힘    200ms
전부 prefers-reduced-motion 존중
```

SIZE 막대는 문자 폭을 실측해 가용 칸 수를 산출합니다.
폰트 로드 완료 · 화면 크기 변경 · 회전 시 자동 재계산.
