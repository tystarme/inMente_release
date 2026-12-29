# inMente 릴리스

논문 · 일정 · 실험 · 행정을 한곳에서 관리하는 연구용 앱 inMente 의 배포 저장소입니다.

## 최신 버전 · 3.8.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.8.1/inMente-Setup-3.8.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.8.1/inMente-3.8.1.apk)

## 릴리스 기록

<!-- INMENTE_RELEASES_START -->
<!-- INMENTE_RELEASE:3.8.1:START -->
### inMente 3.8.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.8.1/inMente-Setup-3.8.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.8.1/inMente-3.8.1.apk)

- **샘플을 분류별로 고르기** — 실험 기록의 '쓴 샘플'에 분류(배치) 칸이 생겼어요. 분류를 고르면 [샘플 더하기]에 그 배치의 샘플만 나와요. '모두'를 고르면 전처럼 한 목록에 나와요.
- **샘플을 한눈에** — [샘플 더하기]를 누르면 샘플 번호가 모두 펼쳐져요. 눌러서 여러 개를 이어서 넣고, 다시 누르면 빠져요. 넣은 샘플 표도 안에서 굴리지 않고 다 보여요.
- **[칸 더하기]를 맨 위로** — 실험 기록의 입력 칸 맨 위에서 바로 칸을 더해요. 더하면 새 칸으로 내려가 바로 적을 수 있어요.
- **날짜 범위로 보기** — 실험 기록(목록 · Workflow) · 샘플 · 분석 · 기록 표에서 기간을 골라 봐요. 최근 1주 · 1달 · 3달 · 6달 · 1년, 또는 [직접 고르기]로 첫날과 끝날을 정해요. 폰의 실험 기록 목록에서는 [거르기] 안에 있어요.
- **Workflow에서 골라서 보관** — [골라서 보관]을 누르고 카드 둘레로 선을 그리면 그 안의 카드만 묶여요. 카드를 눌러 하나씩 넣고 뺄 수도 있어요. 전처럼 판의 카드를 전부 담으려면 [모두 보관]을 눌러요. 가운데 기록만 보관해도 앞 기록에서 보관본 카드로 화살표가 이어져요.
- **분석은 실험 기록 먼저** — 분석 탭에 분석 결과가 있는 실험 기록이 먼저 나오고, 누르면 그 기록의 분석 결과들이 나와요. 기록에 잇지 않은 결과는 맨 끝 '기록 없음'에 모여요. 첫 화면의 [여러 개 고르기]는 결과를 모두 펼쳐서, 다른 기록의 결과끼리도 비교할 수 있어요.
- 고침: 폰에서 할 일을 합치라고 자꾸 묻던 문제. 이제 양쪽에서 고친 할 일은 저절로 합쳐지고, 같은 할 일의 날짜 · 시각 · 메모 · 장소를 서로 다르게 고쳤을 때만 그 할 일만 물어요.
- 고침: 실험 기록의 변수 표 · 사진 설명 · 제목에 예전에 적었거나 붙여 넣은 `<->` · `->`가 화살표로 보이지 않던 문제.
- 고침: 실험 기록에서 분석 결과로 건너간 뒤 뒤로 가면, 바로 앞 화면이 아니라 처음 건너간 결과가 다시 열리던 문제.
<!-- INMENTE_RELEASE:3.8.1:END -->

<!-- INMENTE_RELEASE:3.8.0:START -->
### inMente 3.8.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.8.0/inMente-Setup-3.8.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.8.0/inMente-3.8.0.apk)

- **Cycling 구간 표시** — '시간에 따른 전압' · '누적 용량에 따른 전압' 그래프 위에 이름 붙인 양마다 어느 구간인지 ↔ 화살표와 이름을 달아요. 이름 아래 줄에는 그 양의 용량을 적어요. 좁은 화면에서 이름이 겹치면 번호로 줄이고 그래프 아래 번호표에 이름 · 용량을 붙여요. 그림으로 저장해도 같아요.
- **사이클 범위 표시** — 같은 두 그래프의 가로 눈금 아래에 사이클마다 ↔ 화살표와 번호를 달아요(측정 파일이 하나일 때). 사이클이 많아 번호가 겹치면 1, 5, 10 …처럼 건너뛰어 적어요.
- **누적 용량에 따른 전압 그래프** — 측정 처음부터 충전량과 방전량을 계속 더한 용량을 가로축으로 그려요.
- **볼 사이클 고르기** — 전압 곡선 · dQ/dV 그래프 위 '사이클' 번호 단추로 보고 싶은 사이클만 켜고 끌 수 있어요([처음 · 둘째 · 끝] · [모두] · [모두 끄기]). 사이클을 모두 담아요(50개가 넘으면 고르게 50개까지).
- **이름 붙인 양 곡선은 따로** — 같은 구간의 사이클 곡선을 덮어 범례에만 보이던 일이 없도록, 이름 붙인 양의 전압 곡선 · dQ/dV는 따로 그래프로 그려요.
- **분석 목록 갈래별로 보기 · 여러 개 고르기** — 목록 위 [Cycling] · [XRD] … 단추로 그 갈래만 봐요. [여러 개 고르기]로 골라 [비교](같은 갈래 그래프를 겹쳐 · Cycling은 이름 붙인 양 표를 나란히) · [기록에 잇기] · [휴지통으로]를 한꺼번에 할 수 있어요(폰에서도).
- **저장한 분석 결과에서 바로 AI 요약 쓰기** — 측정 파일을 다시 고르지 않고 [AI 요약 쓰기]를 누르면 돼요(PC · 모든 분석). 마음에 안 들면 [앞 요약으로 되돌리기]로 되돌려요.
- **AI에게 자료 함께 주기** — 이은 실험 기록을 기본으로 참고하고(끌 수 있어요), 'AI에게 바라는 것'을 직접 적고, 참고 자료(글 파일 · PDF)를 5개까지 붙일 수 있어요. 단계 짝짓기와 요약이 함께 써요. 붙인 자료는 저장하지 않아요.
- **저장한 단계 짝짓기 고치기** — [설정 고쳐 다시 분석]을 누르면 바로 계산하고(XRD 정련은 빼고), [짝짓기 고치기]로 저장한 짝짓기를 이어서 고쳐요. AI 없이 [직접 짝짓기]도 돼요. 짝짓기가 없어 구간 ↔이 안 나오는 결과에는 까닭과 [단계 짝짓기] 단추가 보여요.
- 고른 측정 파일을 이 PC가 기억해서, 앱을 다시 켜도 다시 고르지 않아도 돼요. 이 PC에서 처음 여는 파일이면 그 파일이 채워진 창이 열리고, [열기]만 누르면 이어서 계산해요.
- **장비 예약 [로그인 지우기]** — 예약 웹판이 읽기 전용으로만 보이는 등 꼬였을 때, 일정 → [장비 예약] → [예약하기(웹판)] 위 [로그인 지우기]로 이 PC에 남은 예약 웹판의 로그인 · 쿠키를 지우고 다시 로그인할 수 있어요(PC).
- 고침: 다시 분석할 때 같은 측정 파일을 다시 고르면 저장한 짝짓기와 AI 요약이 지워지던 문제.
- 예전에 저장한 Cycling 결과는 [설정 고쳐 다시 분석]을 한 번 하면 구간 표시 · 사이클 범위 · 누적 용량 그래프 · 모든 사이클이 생겨요.
<!-- INMENTE_RELEASE:3.8.0:END -->

<!-- INMENTE_RELEASE:3.7.0:START -->
### inMente 3.7.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.7.0/inMente-Setup-3.7.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.7.0/inMente-3.7.0.apk)

- **결과 그래프를 측정 파일 하나씩** — 측정 파일을 여럿 넣어 분석한 결과는 그래프 위 '측정 파일' 단추로 하나를 고르면 그 파일만(배경선 · 맞춘 곡선까지) 보여요. '겹쳐 보기' 그래프는 그대로예요.
- **저장한 분석 결과 고치기** — 제목을 눌러 바꾸고, 이은 실험 기록을 바꾸거나 끊고, '메모' · 'AI 요약' 칸을 고칠 수 있어요(폰에서도). PC에서는 [설정 고쳐 다시 분석]으로 지난 설정 · 파일이 채워진 분석 화면을 열어 같은 결과에 덮어 저장해요.
- **분석 그래프를 그림으로 저장** — 모든 분석(두 칸 그래프 · Cycling · XRD · XRD 정련)의 그래프마다 [그림으로 저장]이 생겼어요(PC). 흰 바탕 PNG(2400×1600)에 제목 · 범례가 들어가고, 측정 파일을 골랐으면 그 파일만 그려요. 저장한 뒤 [탐색기에서 보기]로 바로 열 수 있어요.
- 예전(3.4.0 ~ 3.6.0)에 저장한 XRD 결과도 파일이 여럿이면 하나씩 볼 수 있어요. 배경선 · 맞춘 곡선은 다시 분석하면 생겨요.
<!-- INMENTE_RELEASE:3.7.0:END -->

<!-- INMENTE_RELEASE:3.6.0:START -->
### inMente 3.6.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.6.0/inMente-Setup-3.6.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.6.0/inMente-3.6.0.apk)

- **XRD 정련(GSAS-II)** — 새 분석에 'XRD 정련' 갈래가 생겼어요. 측정 파일 하나와 상마다 결정 구조 파일(CIF, 4개까지)을 고르면, 따로 설치한 GSAS-II로 Rietveld 정련을 해서 격자 상수 · 상 무게 비율 · Rwp · GOF를 알려 줘요. GSAS-II는 앱에 들어 있지 않아요 — 처음 한 번 설치한 GSAS-II 폴더를 골라 주세요(설치 방법 문서 docs/source/inMente_GSAS-II_Windows_install.md).
- 정련은 배경 · 눈금 → 격자 · 시료 높이 → 상 비율 → (켠 상만) 결정 쏠림 → 피크 폭 · 모양 순서로 차례차례 해요. '정련 단계' 표에서 단계마다 Rwp가 얼마나 내려갔는지 볼 수 있어요.
- 결과 그래프에 측정 점 · 계산선 · 배경 · 차이(아래쪽) · 상마다 반사 자리 막대가 그려져요. 격자 상수는 8.3530(10) Å처럼 불확도를 괄호로 적어요.
- 압연 구리 호일처럼 결정이 한쪽으로 쏠린 상은 '결정 쏠림 보정'을 켜면 피크 세기를 맞춰 줘요. 범위 안 반사가 적은 상에 켜면 무게 비율을 믿기 어렵다고 알려 줘요.
- 장비 파라미터 파일(.instprm)을 고르면 결정 크기 · 미세 변형도 정련해요. 없으면 피크 폭을 직접 맞춰요.
- 점이 아주 많은 그래프(측정 점 수천 개)에서 점이 선을 가리지 않게 작게 · 선 아래에 그려요.
<!-- INMENTE_RELEASE:3.6.0:END -->

<!-- INMENTE_RELEASE:3.5.0:START -->
### inMente 3.5.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.5.0/inMente-Setup-3.5.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.5.0/inMente-3.5.0.apk)

- **XRD 표준 패턴과 맞춰 보기** — 새 분석 XRD의 '표준 패턴'에서 결정 구조 파일(CIF)을 고르면, 앱이 측정 파장으로 표준 패턴을 계산해 그래프 아래에 막대로 그려요. CIF는 COD(crystallography.net)에서 무료로 받을 수 있어요.
- 피크 표에 '표준' 칸이 생겨, 측정 피크마다 어느 상의 어느 면인지 적어요(예: LTO 400 · Cu 111 — 겹친 피크는 둘 다). 표준마다 표준 피크를 측정에서 찾았는지 · 자리 차이(Δ2θ)를 보여 주고, 어느 표준에도 없는 피크는 따로 알려 줘요.
- 논문 값 같은 피크 목록을 붙여 넣어 표준으로 쓸 수도 있어요(줄마다 '2θ 세기 hkl' — 첫 칸을 d로 바꿀 수 있음). 맞춤 허용(°)으로 얼마나 가까우면 같은 피크로 볼지 정해요.
- '배경 뺀 패턴 · 피크' 그래프에서 피크 점들이 선으로 이어져 그래프를 가로지르던 것을 고쳤어요 — 이제 점만 찍혀요.
<!-- INMENTE_RELEASE:3.5.0:END -->

<!-- INMENTE_RELEASE:3.4.1:START -->
### inMente 3.4.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.4.1/inMente-Setup-3.4.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.4.1/inMente-3.4.1.apk)

- **XRD 분석이 '모르는 분석이에요: xrd'로 멈추던 것을 고쳤어요** — 앱이 분석을 넘기기 전에 확인하는 목록에 XRD가 빠져 있었어요. 이제 XRD를 고르고 [분석하기]를 누르면 피크 표와 그래프가 나와요.
- 화면 · 앱 · 분석 도우미의 분석 갈래 목록이 서로 어긋나면 시험에서 바로 걸리게 했어요.
<!-- INMENTE_RELEASE:3.4.1:END -->

<!-- INMENTE_RELEASE:3.4.0:START -->
### inMente 3.4.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.4.0/inMente-Setup-3.4.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.4.0/inMente-3.4.0.apk)

- **분석 XRD** — 새 분석에서 'XRD'를 고르고 Bruker .raw · .dql 또는 2θ · 세기 두 칸짜리 글 파일을 넣으면, 배경선을 빼고 피크를 찾아 피크 표(2θ · d · 높이 · 상대 세기 · 면적 · FWHM · 결정 크기)를 만들어요.
- Kα1 · Kα2를 함께 맞춰, 한 피크가 두 개로 세어지지 않아요. 결정 크기는 Scherrer 식으로 내고, 장비 폭을 적으면 그만큼 빼요.
- 그래프: 원래 패턴과 배경선, 배경 뺀 패턴과 맞춘 곡선 · 피크 점. 파일을 여럿 넣으면 가장 큰 피크를 100으로 맞추고 위로 띄워 겹쳐 보여요.
- 설정 칸: 관구(비우면 파일에 적힌 값) · Kα2 함께 맞추기 · 2θ 범위 · 피크 문턱 · 장비 폭 · Scherrer K. 범위를 벗어난 값은 빼고 알려 줘요.
- 분석 도우미에 계산 묶음(numpy · scipy · pybaselines — 모두 BSD 라이선스)이 들어가 설치 파일이 커졌어요. Cycling · 두 칸 그래프는 예전 속도 그대로예요.
<!-- INMENTE_RELEASE:3.4.0:END -->

<!-- INMENTE_RELEASE:3.3.0:START -->
### inMente 3.3.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.3.0/inMente-Setup-3.3.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.3.0/inMente-3.3.0.apk)

- **폰에서 바꾼 상태 · 숫자가 원래대로 돌아가던 것을 고쳤어요** — 폰 저장소는 파일을 고쳐도 '고친 시각'이 바뀌지 않아, 글자 수가 같은 고침(계획 ↔ 진행 중, 2.84 → 2.85 같은 것)을 앱이 안 바뀐 것으로 봤어요. 그래서 화면이 옛 값으로 돌아가고 서버로도 올라가지 않았어요. 이제 앱이 쓴 파일은 바뀐 것으로 알아보고, 쓴 뒤 고친 시각도 직접 찍어요. 업데이트 뒤 첫 동기화 때 폰 파일을 한 번 모두 다시 읽어, 그동안 올라가지 못한 고침도 올려요.
- 위젯에서 할 일을 체크할 때도 고친 시각을 찍어, 앱이 그 체크를 놓치지 않아요.
- **Cycling 단계 나누기** — 충방전 파일을 장비가 한 일의 차례(휴지 · 정전류 · 정전압 · 전류가 바뀌는 곳)로 나눈 '단계' 표와 '시간에 따른 전압' 그래프가 생겼어요.
- **AI로 단계 짝짓기** — 측정 순서(표를 붙여 넣거나 실험 기록 본문에서 가져오기)를 적고 누르면, AI가 단계마다 측정 순서 이름을 붙이고 Q_pre 같은 이름 붙은 양을 단계 묶음으로 제안해요. 측정 순서와 안 맞는 곳도 알려 줘요. 고친 뒤 [이대로 다시 계산]하면 그 묶음으로 용량을 다시 세요(AI는 묶는 법만, 계산은 앱이). 사이클 번호가 없거나 반복 측정이 아니어도 쓸 수 있어요.
- **AI 요약** — 결과 표의 숫자로 짧은 요약을 써 주고, 고쳐서 결과 파일에 함께 저장해요. AI에게는 단계표 · 결과 표 · 적은 측정 순서만 보내요(측정 원본은 보내지 않아요).
<!-- INMENTE_RELEASE:3.3.0:END -->

<!-- INMENTE_RELEASE:3.2.0:START -->
### inMente 3.2.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.2.0/inMente-Setup-3.2.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.2.0/inMente-3.2.0.apk)

- **분석 탭에 Cycling이 생겼어요** — 충방전 기록(WonATech .wrd를 그대로 · BioLogic EC-Lab에서 글로 내보낸 파일)을 고르면 사이클별 용량 · 쿨롱 효율 · 전압 곡선 · dQ/dV 그래프와 사이클 요약 표를 만들어요.
- 사이클은 충전 · 방전 흐름으로 나눠요(사이클 번호가 비어 있는 파일도 돼요). 끝 전압이 바뀌는 특별한 측정도 볼 수 있게 '충전 · 방전 덩어리' 표(시작 → 끝 전압 · 평균 전류)를 함께 보여요.
- **활물질 질량** — 실험 기록에서 [분석하기]로 시작하면, 기록의 쓴 샘플에서 계산한 활물질 질량((전극 질량 − 집전체 몫) × 활물질 비율)을 눌러 넣을 수 있어요. 비워 두면 .wrd에 적힌 셀 무게로 mAh/g을 내요.
- 분석 결과에 그래프를 여러 장 담을 수 있게 됐어요. 사이클 축은 정수 눈금으로, 폰에서도 그래프가 화면 폭에 맞게 그려져요.
<!-- INMENTE_RELEASE:3.2.0:END -->

<!-- INMENTE_RELEASE:3.1.0:START -->
### inMente 3.1.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.1.0/inMente-Setup-3.1.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.1.0/inMente-3.1.0.apk)

- **주간 보고에 댓글 · 교수님 코멘트 칸이 생겼어요** — 보고를 펼치면 본문 아래에 [댓글]과 [교수님 코멘트]가 따로 있어요. 슬랙 스레드에 댓글을 달듯 글과 사진(그래프 캡처 등)을 하나씩 올려요. 사진은 [사진 더하기]나 붙여 넣기(Ctrl+V)로 넣어요.
- 올린 댓글 · 코멘트는 고치기 · 복사 · 지우기를 할 수 있고, 지운 뒤 잠깐 [되돌리기]가 떠요. 본문은 그대로이고, 본문 [복사]에는 댓글이 섞이지 않아요.
- 댓글은 보고와 같은 달 폴더의 comments 폴더에 따로 저장돼 폰과 동기화돼요. 보고를 지우면 그 댓글도 함께 휴지통으로 가요.
- 분석 탭 갈래에 EIS(임피던스 — Nyquist · Bode · 등가 회로 맞추기 · DRT)를 '준비 중'으로 더했어요.
<!-- INMENTE_RELEASE:3.1.0:END -->

<!-- INMENTE_RELEASE:3.0.0:START -->
### inMente 3.0.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v3.0.0/inMente-Setup-3.0.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v3.0.0/inMente-3.0.0.apk)

- **실험 페이지에 '분석' 탭이 생겼어요** — [기록 · 샘플 · 분석]. 측정 결과를 분석해 그래프 · 표로 보고 실험 폴더에 저장해요. 갈래는 두 칸 그래프부터 시작하고, Cycling · XRD · XPS · SEM은 차례로 더해져요(지금은 '준비 중').
- **두 칸 그래프** — 글로 된 측정 파일(.txt · .csv · .xy 등)을 고르면 숫자 칸을 읽어 그래프로 그려요. 가로 · 세로 칸을 고를 수 있고, 파일을 여러 개 고르면 한 그래프에 겹쳐 보여요. BioLogic EC-Lab에서 글로 내보낸 파일도 읽어요.
- 실험 기록 화면에 '분석' 줄이 생겼어요 — [분석하기]를 누르면 그 기록에 이어 분석하고, 저장한 결과는 기록에서 바로 열어요.
- 분석은 PC에서 해요. 저장한 결과(그래프 · 표)는 동기화로 폰에서도 볼 수 있어요. 결과를 지우면 휴지통으로 가요(실험 설정의 휴지통에서 되살리기).
<!-- INMENTE_RELEASE:3.0.0:END -->

<!-- INMENTE_RELEASE:2.17.0:START -->
### inMente 2.17.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.17.0/inMente-Setup-2.17.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.17.0/inMente-2.17.0.apk)

- **샘플 라벨(샘플명)을 바꿀 수 있어요** — 배치 화면 라벨 옆 연필을 누르면 그 자리에서 바꿔요. 파일 이름과, 그 라벨을 쓴 실험 기록의 '쓴 샘플'도 함께 바뀌어요.
- **전극 일괄 입력** — 전극 목록 위 [일괄 입력]에서 칸(변수)을 고르고 값을 적으면, 고른 전극들에 한 번에 넣어요. 값을 비우고 누르면 그 칸을 지워요.
- 주간 보고 [복사]가 화면에서 직접 긁어 복사한 것과 같게 복사돼요(전에는 원문 기호 `- ` · `**`가 그대로 붙는 곳이 있었어요).
- 폰에서 실험 기록 · 전극 기록의 숫자를 고치면 원래 숫자로 되돌아가던 문제를 막았어요.
- 폰 위젯에서 할 일을 체크하거나 풀면 바로 동기화해요.
<!-- INMENTE_RELEASE:2.17.0:END -->

<!-- INMENTE_RELEASE:2.16.8:START -->
### inMente 2.16.8

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.8/inMente-Setup-2.16.8.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.8/inMente-2.16.8.apk)

- **앱을 켠 직후 첫 동기화가 빨라졌어요** — 노트마다 계산해 둔 지문을 이 기기에 적어 두어, 앱을 다시 켜도 바뀐 노트만 다시 읽어요. 동기화 한 번에 보관함 폴더(휴지통까지)를 여러 번 훑던 것도 한 번으로 줄였어요.
- **노트 링크 · 논문 메모 · 필기 노트 색인이 가벼워졌어요** — 처음 색인할 때 노트를 한꺼번에 몰아 읽지 않고, 그 사이 동기화로 파일이 바뀌어도 읽던 것을 버리지 않아요. 링크 색인이 노트 8개마다 파일탐색기를 다시 그리던 것도 다 읽은 뒤 한 번으로 바꿨어요.
- 보이는 것은 그대로, 속을 더 정리했어요 — 기능끼리 서로 얽힌 곳을 8쌍에서 2쌍으로 줄였어요.
<!-- INMENTE_RELEASE:2.16.8:END -->

<!-- INMENTE_RELEASE:2.16.7:START -->
### inMente 2.16.7

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.7/inMente-Setup-2.16.7.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.7/inMente-2.16.7.apk)

- **동기화가 서버와 덜 주고받아요** — 1분마다 서버의 노트 목록 전체를 받던 것을 지난번 뒤로 바뀐 것만 받고, 새 기기에서 처음 맞출 때 노트를 여러 개씩 한 번에 받아요. 노트 그림도 주소를 여러 장씩 한 번에 받아요.
- 서버의 옛 판 보관이 가벼워졌어요 — 자동 저장마다 쌓이던 판을 10분 단위로 합치고, 저장할 때 그 노트의 옛 판만 정리해요.
- 서버 쪽 준비(Supabase에 SQL 0007 붙여 넣기 · 그림 서버 함수 다시 올리기)를 하기 전에도 전처럼 동작해요.
<!-- INMENTE_RELEASE:2.16.7:END -->

<!-- INMENTE_RELEASE:2.16.6:START -->
### inMente 2.16.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.6/inMente-Setup-2.16.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.6/inMente-2.16.6.apk)

- **보이는 것은 그대로, 속을 정리했어요** — 코드 점검에서 찾은 구조 정리를 마쳤어요. 파일탐색기 화면 · 노트 화면을 작은 조각으로 나누고, 여러 곳에 따로 있던 같은 코드(휴지통 단추 · 폰용 일정 파일 남기기 · 충돌 사본 읽기 · 이 기기 화면 기억 · 달력)를 한 곳으로 모았어요. 화면과 동작은 바뀌지 않아요.
- 앞으로 기능끼리 서로 얽히는 코드가 새로 생기면 시험이 막도록 했어요(더 고치기 쉽고 덜 깨지게).
<!-- INMENTE_RELEASE:2.16.6:END -->

<!-- INMENTE_RELEASE:2.16.5:START -->
### inMente 2.16.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.5/inMente-Setup-2.16.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.5/inMente-2.16.5.apk)

- **할 일 '합칠 사본'이 덜 생겨요** — PC와 폰에서 맞추기 전에 각각 할 일을 고쳐도, 서로 다른 할 일을 고쳤으면(한쪽은 날짜를 옮기고 · 다른 쪽은 새로 더하거나 끝내는 식) 사본 없이 저절로 합쳐요. 같은 할 일을 양쪽에서 다르게 고쳤을 때만 전처럼 골라 합치게 해요. 이 기능은 업데이트한 뒤 한 번 맞추고 나서부터 동작해요.
- **날짜만 옮긴 할 일은 한 줄로** — 합칠 사본 화면에서 다른 기기가 날짜만 옮긴 할 일이 '서버 쪽에만 있음'(새 날짜)과 '이 기기에만 있음'(옛 날짜)으로 갈라져 보이던 것을, '날짜가 바뀜 · 11월 22일 → 11월 23일' 한 줄로 보여요. 처음부터 켜져 있어서 그대로 합치면 그 날로 옮겨져요(전에는 그대로 합치면 같은 할 일이 두 날짜에 겹쳤어요).
<!-- INMENTE_RELEASE:2.16.5:END -->

<!-- INMENTE_RELEASE:2.16.4:START -->
### inMente 2.16.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.4/inMente-Setup-2.16.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.4/inMente-2.16.4.apk)

- **코드 정리(점검 4 · 5차 첫 판)** — 화면에서 하는 일은 그대로이고, 앱 안의 코드를 제자리로 옮기고 겹친 것을 모았어요. 다음 고침이 덜 어긋나게 하려는 정리예요.
- **vault 가져오기에 '프로젝트'가 따로** — 새 vault에 앞 vault를 가져올 때 프로젝트 페이지 · 기록 표(연구일지 등)를 따로 고를 수 있어요. 전에는 '파일탐색기 노트'에 섞여 있었어요.
- **휴지통 이름표** — 지운 프로젝트 페이지 · 논문 묶음이 그냥 '노트' · '파일'이 아니라 '프로젝트 페이지' · '논문 묶음'으로 보여요.
- **새 vault의 프로젝트 목록 틀** — 예시 줄에 특정 사람 · 과제 이름 대신 일반 예시를 적어요.
<!-- INMENTE_RELEASE:2.16.4:END -->

<!-- INMENTE_RELEASE:2.16.3:START -->
### inMente 2.16.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.3/inMente-Setup-2.16.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.3/inMente-2.16.3.apk)

- **덜 기다리게 했어요(코드 점검 2차)** — 앱이 같은 일을 되풀이하던 곳을 줄였어요.
- **실험 · 샘플 페이지** — 노트 하나를 저장할 때마다 모든 기록 · 배치를 다시 읽던 것을, 바뀐 파일만 다시 읽게 했어요. 실험과 상관없는 노트가 바뀌면 파일 목록만 새로 받아요.
- **홈** — 노트를 저장할 때마다(자동 저장) vault 전체를 다시 훑던 것을 멈췄어요.
- **사진 동기화** — 사진을 한 장씩 차례로 옮기던 것을 4장씩 함께 옮겨요(새 기기에서 처음 받을 때 훨씬 빨라요). 바뀐 게 없으면 1분마다 서버 사진 목록 전체를 받지 않고 5분에 한 번만 봐요.
- **화면 멈춤** — 논문 색인 저장 · 라이브러리 폴더 읽기 · 구매 서류 찾기 · 보관본 만들기가 화면을 잠깐 멈추던 것을 뒤에서 하게 했어요.
- **폰 할 일 알림** — 5분마다 기기의 알림 예약을 모두 지우고 다시 걸던 것을, 바뀐 게 있을 때만 다시 걸게 했어요(그 틈에 알림이 빠질 일이 없어요).
<!-- INMENTE_RELEASE:2.16.3:END -->

<!-- INMENTE_RELEASE:2.16.2:START -->
### inMente 2.16.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.2/inMente-Setup-2.16.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.2/inMente-2.16.2.apk)

- **코드 점검에서 찾은 버그를 고쳤어요(1차)** — 앱 전체를 점검해 찾은 작은 버그 12가지예요.
- **PDF 형광펜** — 적는 중에 전원이 끊겨 PDF 끝에 반쯤 쓴 내용이 남으면, 다음에 형광펜을 적을 때 원래대로 되돌린 뒤 적어요.
- **실험 기록 이름** — 하위 폴더에 둔 기록의 제목 끝 숫자(예: `Nafion-212`)가 파일 이름에서 잘리던 것을 고쳤어요.
- **노트 열기** — 실험 기록 · 주간 보고에서 노트를 빠르게 바꿔 열 때 앞 노트 글이 새 노트 자리에 들어갈 수 있던 틈을 막았어요.
- **사진 동기화** — 늘 실패하는 사진(20MB 넘는 사진 등)을 1분마다 끝없이 다시 보내지 않아요. 너무 큰 사진은 한 번 알리고, 실패한 사진은 점점 늦게 다시 해 봐요. 다른 사진은 밀리지 않아요.
- **구글 일정** — 일정을 고치거나 지운 뒤 모든 달력을 다시 불러오지 않아요. 달력 숨기기를 저장하지 못하면 알려요.
- **링크** — `[[Fig 2.1]]`처럼 이름에 점이 든 노트도 찾아가요.
- **그 밖에** — 오류가 '[object Object]'로 보이던 곳 · 승인한 vault 목록 파일이 깨지면 목록이 사라지던 것(이제 따로 남겨 둬요) · 프로젝트를 더하면 `projects.yaml` 줄바꿈이 바뀌던 것 · 할 일 설정이 두 번 저장될 수 있던 것 · AI 요약 언어를 저장하지 못해도 바뀐 듯 보이던 것 · 구글/연구실 로그인이 한 번 꼬이면 계속 안 되던 것을 고쳤어요.
<!-- INMENTE_RELEASE:2.16.2:END -->

<!-- INMENTE_RELEASE:2.16.1:START -->
### inMente 2.16.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.1/inMente-Setup-2.16.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.1/inMente-2.16.1.apk)

- **라이브러리 폴더는 누르면 펼쳐지기만 해요** — 전에는 폴더를 누를 때마다 가운데에 폴더 설명 화면이 떴어요. 메모 자리 정하기 · 별명 바꾸기 · 라이브러리에서 빼기는 폴더를 우클릭하면 나와요.
- **이름 차례가 Windows와 같아요** — 파일탐색기 · 라이브러리 · 프로젝트 · 목록에서 영어 이름이 한글 이름보다 앞에 와요(기호 · 숫자 → 영어 → 한글). 숫자는 값 차례 그대로예요(2 다음 10).
- **[메모 열기]를 누르면 PDF도 함께 떠요** — 라이브러리에서 PDF의 서지를 가져온 뒤 [메모 열기]를 누르거나 PDF를 우클릭해 [메모 열기]를 고르면, 메모와 그 PDF가 나란히 열려요. 전에는 메모만 열렸어요.
- **앱이 쓰는 폴더 안에는 새 폴더를 만들지 않아요** — 논문 묶음(`collections`) · 논문 메모(`papers`) 같은 앱의 폴더 안에서 [새 폴더]를 누르면 만들지 않고 알려 줘요. 앱 밖(Windows 탐색기)에서 그 안에 만든 폴더는 비어 있어도 보여요 — 전에는 비어 있으면 숨겨져 만든 줄 몰랐어요.
- **다른 폴더에 남은 사진 사본도 '안 쓰는 그림 찾기'로 정리해요** — 직접 이름 지은 사진(예: `261015_fig1.png`)도 문서 옆 attachments에 같은 사진이 있으면, 다른 폴더에 남은 사본을 찾아 휴지통으로 옮길 수 있어요(파일탐색기 설정 → 안 쓰는 그림 → [찾기]). 문서의 사진은 깨지지 않아요.
<!-- INMENTE_RELEASE:2.16.1:END -->

<!-- INMENTE_RELEASE:2.16.0:START -->
### inMente 2.16.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.16.0/inMente-Setup-2.16.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.16.0/inMente-2.16.0.apk)

- **실험 기록의 파일 이름이 제목을 따라가요** — 기록의 제목 · 날짜 · 프로젝트를 바꾸면 파일 이름(`날짜_제목`)도 함께 바뀌어요. 전에는 처음 만들 때 이름에 머물러, 제목을 (3)에서 (4)로 고쳐도 파일은 (3)이었어요. 다른 노트에서 그 기록을 가리키는 [[링크]]도 함께 고쳐지고, 이전 기록과의 이어짐도 그대로예요.
- **사진이 그 문서 옆 attachments 폴더에 자리 잡아요** — 문서가 쓰는 사진이 다른 폴더의 attachments에 들어 있으면, 그 문서를 열거나 나갈 때 문서 옆 attachments로 옮겨요(다른 문서도 쓰는 사진은 그대로). 바깥에서 넣은 사진 · 다른 문서에서 잘라 붙인 글의 사진도 제자리를 찾아가요.
- **문서를 다른 폴더로 옮기면 사진도 옮겨져요** — 전에는 사진을 복사만 해서 옛 폴더에 사본이 남았고, 직접 이름을 지은 사진은 따라가지 않았어요. 이제 다른 문서가 쓰지 않는 사진은 함께 옮겨요.
- **같은 이름의 사진이 두 곳에 있어도 깨지지 않아요** — 사진 이름만 적은 경우, 같은 이름의 사진이 여러 폴더에 있으면 전에는 사진이 보이지 않았어요. 이제 그 문서 옆 attachments의 사진을 보여 줘요.
<!-- INMENTE_RELEASE:2.16.0:END -->

<!-- INMENTE_RELEASE:2.15.2:START -->
### inMente 2.15.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.15.2/inMente-Setup-2.15.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.15.2/inMente-2.15.2.apk)

- **실험 기록의 '쓴 샘플' 표가 이름 차례예요** — 전에는 넣은 차례 그대로라 #11 · #12 · #5 · #7처럼 섞여 보였어요. 이제 #5 · #7 · #11 · #12처럼 숫자는 크기대로 놓여요. 기록 파일에 적힌 차례는 그대로예요.
- **[샘플 더하기] 목록도 배치 안은 번호 차례** — 한 배치의 샘플이 파일에 적힌 차례가 아니라 번호 차례로 나와요.
<!-- INMENTE_RELEASE:2.15.2:END -->

<!-- INMENTE_RELEASE:2.15.1:START -->
### inMente 2.15.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.15.1/inMente-Setup-2.15.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.15.1/inMente-2.15.1.apk)

- **폰 위젯에 구글 일정도 떠요** — 일정 화면에는 구글 캘린더 일정(PC가 받아 둔 것)이 함께 보이는데, 위젯에는 inMente에 직접 넣은 일정만 나와 오늘 구글 일정이 위젯에 안 떴어요. 이제 하루 종일 · 여러 날 · 시각 있는 일정이 시간 차례로 함께 나와요.
- **위젯이 앱과 같게 새로 고쳐져요** — 앱에서 동기화가 끝날 때마다, 그리고 앱에서 홈 화면으로 나갈 때 위젯을 바로 새로 그려요. 전에는 받아 온 할 일이 앱에는 보여도 위젯에는 안 나올 때가 있었어요.
- **위젯 [↻]를 앱이 뒤에 있을 때 눌러도 돼요** — 앱이 뒤에 열려 있으면 그 앱에 맡겼는데, 폰이 뒤에 있는 앱을 멈춰 두면 아무 일도 안 일어났어요. 이제 앱이 꺼져 있을 때처럼 위젯이 따로 할 일을 맞추고 새로 그려요.
- **실험 · 주간 보고 · 행정에서도 앞으로 가기** — 기록 · 샘플 배치 · 보고 · 건을 연 뒤 뒤로 가면 목록, 앞으로 가면(Alt+→ · 마우스 앞으로 단추) 그 화면으로 다시 가요. 전에는 뒤로만 되고 앞으로는 안 됐어요. 폰 뒤로 가기도 같은 차례를 따라요.
- **실험 기록의 [샘플 더하기]는 이름 차례** — 같은 프로젝트 배치를 먼저, 그 안은 이름 차례예요(LFP9 다음 LFP10). 전에는 최근 배치 먼저였어요.
<!-- INMENTE_RELEASE:2.15.1:END -->

<!-- INMENTE_RELEASE:2.15.0:START -->
### inMente 2.15.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.15.0/inMente-Setup-2.15.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.15.0/inMente-2.15.0.apk)

- **프로젝트 — 왼쪽 위 [←]로 위 페이지에** — 페이지 안의 페이지에 들어가면 맨 위 왼쪽에 [←] 단추가 생겨요. 누르면 한 단계 위 페이지로 나와요(노션처럼). 옆의 길(LEA › 아이디어 정리 › 지금 페이지)은 지금 페이지 이름까지 보여 주고, 길의 이름을 누르면 그 페이지로 바로 가요.
- 페이지를 연 바로 그 순간에 길을 누르면 방금 연 페이지로 되돌아가던 것 — 이제 누른 곳으로 가요.
<!-- INMENTE_RELEASE:2.15.0:END -->

<!-- INMENTE_RELEASE:2.14.0:START -->
### inMente 2.14.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.14.0/inMente-Setup-2.14.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.14.0/inMente-2.14.0.apk)

- **오탈자 밑줄을 앱 전체에서 켜고 꺼요** — 설정 › 화면 › '오탈자 밑줄'에서 [켬 · 끔]을 고르면 노트 · 주간 보고 · 프로젝트 기록 · 메모 · 입력 칸 모두에 바로 적용돼요(한글 · 영어). 전에는 파일탐색기 글 화면에만 있었고, 주간 보고 · 프로젝트 기록 · 메모 글 상자에는 밑줄이 아예 나오지 않았어요. 파일탐색기 보기 설정의 칸도 같은 설정이고, 전에 거기서 꺼 두었다면 꺼진 채로 이어져요. 폰은 키보드가 밑줄을 따로 그릴 수 있어요.
<!-- INMENTE_RELEASE:2.14.0:END -->

<!-- INMENTE_RELEASE:2.13.0:START -->
### inMente 2.13.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.13.0/inMente-Setup-2.13.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.13.0/inMente-2.13.0.apk)

- **주간 보고 [복사]** — 보고를 펼친 아래([고치기] 옆)와 고치는 화면 위에 [복사] 단추가 생겼어요. 노션 · 메일 · 워드에 붙이면 글머리 · 번호 · 굵게 · 들여쓰기가 모양 그대로 들어가고, 카톡처럼 글만 받는 곳에는 `- ` 글머리와 들여쓰기가 그대로 들어가요. 고치는 중이면 저장 전 글도 그대로 복사해요.
- **새 보고의 틀을 직접 고쳐요** — 주간 보고 설정(⚙) 아래 '새 보고의 틀'에서 [이번 주 보고]를 누를 때 들어갈 글을 고쳐 [틀 저장]을 누르면 그 틀로 만들어요. 정한 틀이 없으면 전처럼 지난 보고의 큰 번호 항목을 따라요. 어느 쪽이든 '이번주 목표' 밑이 비어 있으면 지난 보고의 '다음주 목표'를 옮겨 와요. [지난 보고 따르기로 되돌리기]로 정한 틀을 지울 수 있어요. PC와 폰이 같은 틀을 쓰니 **폰도 이 판으로 올려 주세요**(옛 판이 주간 보고 설정을 고쳐 쓰면 정한 틀이 지워질 수 있어요).
- 주간 보고 목록을 다 읽기 전에 [이번 주 보고]를 누르면 지난 보고의 '다음주 목표'가 옮겨 오지 않던 것 — 이제 목록을 읽은 뒤에 눌러져요.
<!-- INMENTE_RELEASE:2.13.0:END -->

<!-- INMENTE_RELEASE:2.12.6:START -->
### inMente 2.12.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.6/inMente-Setup-2.12.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.6/inMente-2.12.6.apk)

- **폰에서 글 맨 아래를 쓸 때 화면이 위아래로 흔들리던 것 고침** — 주간 보고처럼 긴 글의 맨 아래에서 치면 위쪽 단추 줄이 접혔다 펴졌다를 아주 빠르게 되풀이해 화면이 깜빡이며 흔들렸어요. 단추 줄을 접거나 펴면 글 칸 길이가 바뀌어 화면이 저절로 조금 움직이는데, 그걸 '위로 굴렸다'로 잘못 알아들었어요. 이제 접고 편 직후의 저절로 생긴 움직임은 무시해요 — 노트 · 기록 표 기록 · 할 일 메모에서도 같아요. 아래로 굴리면 접히고 위로 조금 굴리면 펴지는 것은 그대로예요.
<!-- INMENTE_RELEASE:2.12.6:END -->

<!-- INMENTE_RELEASE:2.12.5:START -->
### inMente 2.12.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.5/inMente-Setup-2.12.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.5/inMente-2.12.5.apk)

- **Alt+→로 앞으로 가기** — 전에는 Alt+←(뒤로)만 되고 Alt+→(앞으로)는 먹지 않았어요. 이제 Alt+← · Alt+→가 마우스 뒤로 · 앞으로 단추와 똑같이 움직여요 — 파일탐색기에서는 앞서 본 노트 · 폴더로, 그 밖에서는 앞서 본 페이지로 오가요. 노트를 고치는 중에 Alt+화살표는 전처럼 커서를 옮기고, 창이 열려 있을 때 Alt+←는 전처럼 그 창을 닫아요.
<!-- INMENTE_RELEASE:2.12.5:END -->

<!-- INMENTE_RELEASE:2.12.4:START -->
### inMente 2.12.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.4/inMente-Setup-2.12.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.4/inMente-2.12.4.apk)

- **노트 편집 화면에서도 화살표로 보여요** — 노트 · 기록 표 기록 · 할 일 메모를 고칠 때 `->` `<-` `<->` `=>` `<=` `-->` 등을 치면 그 자리에서 읽기 화면과 같은 화살표(→ ← ↔ ⇒ ⇐ ⟶)로 보여요. 파일에는 `->` 그대로 저장돼요(다른 앱 · 내보내기에서도 그대로). 커서는 화살표를 한 글자처럼 건너고, 화살표 바로 뒤에서 지우기를 누르면 `-`만 남아요(`<->`는 `<-`). 코드 · 수식 안과 `\->`처럼 막은 것은 그대로예요.
<!-- INMENTE_RELEASE:2.12.4:END -->

<!-- INMENTE_RELEASE:2.12.3:START -->
### inMente 2.12.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.3/inMente-Setup-2.12.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.3/inMente-2.12.3.apk)

- **실험 기록 — 변수 표 · 사진 설명 · 제목 칸에서도 화살표가 돼요** — 본문 같은 글 칸에서만 `->` `<-` `<->` `=>`를 치면 화살표(→ ← ↔ ⇒)로 바뀌었고, 변수 표의 변수 · 값 · 단위 칸과 표 밑 메모, 사진 설명, 기록 제목, 새 기록 제목, 기록 표 기록 제목에서는 `->` 그대로 남았어요. 이제 이 칸들에서도 치는 그 자리에서 화살표로 바뀌어요(붙여 넣은 글 · 수식 · 코드 안은 그대로).
- **큰 메뉴를 오가도 보던 화면 그대로** — 왼쪽 메뉴로 다른 곳에 갔다 돌아오면 늘 맨 처음 화면으로 돌아갔어요(예: 프로젝트 안 하위 페이지를 보다가 일정에 다녀오면 프로젝트 첫 화면). 이제 프로젝트는 보던 페이지 · 표 · 기록으로, 실험은 열어 둔 기록 · 보관본 · 샘플 배치로, 주간 보고는 열어 둔 보고와 펴 둔 연도 · 달로, 행정은 열어 둔 건으로 돌아와요. 파일탐색기 · 일정은 전부터 기억했어요. 이 기억은 앱을 켜 둔 동안만이에요(다시 켜면 전처럼 열어요). 홈의 프로젝트 바로가기는 그 프로젝트의 첫 페이지로 열어요.
<!-- INMENTE_RELEASE:2.12.3:END -->

<!-- INMENTE_RELEASE:2.12.2:START -->
### inMente 2.12.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.2/inMente-Setup-2.12.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.2/inMente-2.12.2.apk)

- **찾기를 새로 짰어요** — 이제 화면은 찾은 글을 따로 다시 찾지 않고, 노트 원문에서 찾은 바로 그 자리를 칠해요. 그래서 원문과 화면 모양이 다른 곳도 빠짐없이 칠해져요: 수식(예: `E_0` → 그 수식 전체) · 화살표(`->` → `→`) · `\*` 같은 기호 · 굵게 · 각주 · 링크 글. 편집 보기에서 글 모양으로 그려진 부분에도 칠하고, '3/10' 같은 수와 칠한 곳이 늘 같아요. 다음 · 이전으로 가면 칠한 그 자리가 화면 가운데로 와요(어림하지 않아요). 도구 줄 단추로 찾기를 닫아도 칠한 것이 남지 않아요.
- **필기 노트 — 보던 자리를 지켜요** — PDF를 옆에 띄웠다 닫거나 쪽 너비 배율을 바꾸면 보던 곳이 다른 곳으로 튀었어요. 이제 화면 맨 위에 있던 글이 그대로 맨 위에 있어요.
- **필기 노트 — 줄 앞 공백 때문에 생기던 회색 코드 상자 고침** — 한 줄 수식($$…$$) · 그림 · 제목 바로 다음 줄을 탭이나 공백 네 칸 이상으로 들여 쓰면(예: 탭 다음에 `-> …`), 그 줄이 가로 스크롤이 달린 회색 코드 상자로 보였어요. 이제 보통 노트처럼 글로 보여요.
- **긴 필기 노트 편집이 가벼워졌어요** — 120쪽쯤 되는 필기 노트에서 치다가 잠깐 멈출 때마다 노트 전체를 다시 훑느라 화면이 잠깐씩 멈췄어요. 이제 그림 줄이 바뀔 때만 다시 찾고, 쪽을 다시 그릴지는 치다 멈췄을 때 한 번만 보고, 서식 단추 줄은 글자마다 다시 그리지 않아요(잰 값: 쉬었다 친 첫 글자 약 400ms → 약 30ms).
<!-- INMENTE_RELEASE:2.12.2:END -->

<!-- INMENTE_RELEASE:2.12.0:START -->
### inMente 2.12.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.12.0/inMente-Setup-2.12.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.12.0/inMente-2.12.0.apk)

- **일정 탭을 하나로** — [내 일정]과 [구글 캘린더]를 [일정] 하나로 합쳤어요. 구글 일정과 inMente 일정이 한 달력 · 그날 목록에 함께 보여요(폰은 PC가 받아 둔 구글 일정을 함께 보기만).
- **구글 캘린더 일정 고치기(PC)** — [일정]에서 구글 일정을 더하고 · 고치고 · 지울 수 있어요. 처음 한 번 설정 → 구글 캘린더에서 [다시 로그인]하고 캘린더 항목에 모두 체크해 주세요. 그사이 폰이나 구글 웹에서 바뀐 일정은 덮어쓰지 않고 알려요. 지운 일정은 구글 캘린더 휴지통으로 가고, 바로 [실행취소]할 수 있어요.
- **장비 예약 달력** — 일정 → [장비 예약] → [달력]에서 예약을 inMente 모양으로 봐요: 한 달 달력(내 예약은 진하게)과 고른 날의 장비별 시간표(겹친 예약은 줄을 나눔 · 사용 금지 시간 · 승인 대기 · 반복 · 점검중 표시 · 지금 시각). 예약을 누르면 [예약하기](웹판)로 가요. 설정 → 연구실 예약에서 연구실 계정으로 한 번 로그인해 주세요. [폰에서도 보기]를 켜 두면 폰에서도 보여요.
- **동기화 — 못 옮긴 그림의 까닭** — '못 옮긴 것 n개'가 무엇이고 왜인지 그림 이름과 까닭을 보여요. 서버의 그림 함수가 옛 판이면 다시 배포하라고 알려요.
<!-- INMENTE_RELEASE:2.12.0:END -->

<!-- INMENTE_RELEASE:2.11.0:START -->
### inMente 2.11.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.11.0/inMente-Setup-2.11.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.11.0/inMente-2.11.0.apk)

- **연구실 장비 예약 — 웹판이 inMente 창 안에 그대로** — 일정 화면에 [장비 예약] 탭이 생겼어요(PC). 예약 웹판이 따로 뜨는 창이 아니라 그 칸에 그대로 떠서, 예약 · 고치기 · 취소를 inMente 안에서 해요. 처음 한 번 연구실 구글 계정으로 로그인하면 30일 동안 남고, 따로 뜨는 창과 로그인을 같이 써요. 칸 위의 [따로 창으로]를 누르면 전처럼 창으로도 열려요. 폰은 전처럼 [연구실 예약] 단추로 크롬에서 열어요.
<!-- INMENTE_RELEASE:2.11.0:END -->

<!-- INMENTE_RELEASE:2.10.2:START -->
### inMente 2.10.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.10.2/inMente-Setup-2.10.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.10.2/inMente-2.10.2.apk)

- **주간 보고 AI 초안 — 내가 쓴 지난 보고를 본보기로** — 바로 앞 보고 한 편만 보던 것을, 연구 경과를 쓴 지난 주간 보고 최근 6편을 함께 보내 글버릇(요약은 결론 한두 줄 · 연구 경과는 결과와 해석을 한 줄에 · 명사형 끝맺음 · 영어 용어 그대로)을 따르게 했어요. 이번주 목표는 지난 보고의 다음주 목표에서 이어 받고, 다음주 목표는 이번 결론에서 따라 나오는 다음 실험으로 적어요. 연구실 주간 보고 지침(교수님 Purpose · 선배 작성법)은 그대로 들어가요.
<!-- INMENTE_RELEASE:2.10.2:END -->

<!-- INMENTE_RELEASE:2.10.1:START -->
### inMente 2.10.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.10.1/inMente-Setup-2.10.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.10.1/inMente-2.10.1.apk)

- **주간 보고 AI 초안 — 기간 밖 기록이 다 뜨던 것 고침** — 2.10.0에서 기록 표의 달 파일이 이번 보고 기간에 처음 동기화 서버에 올라갔으면(노션에서 옮겨 온 것 등), 그 안의 옛 기록까지 모두 "새로 생김"으로 떴어요. 이제 날짜가 기간 밖인 기록은 이런 이유로는 뜨지 않고, 날짜가 기간 안인 기록만 "새로 생김"으로 보여요. 실험 기록도 같아요 — 날짜가 기간 밖이면 "새로 생김"으로 골라 두지 않아요.
<!-- INMENTE_RELEASE:2.10.1:END -->

<!-- INMENTE_RELEASE:2.10.0:START -->
### inMente 2.10.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.10.0/inMente-Setup-2.10.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.10.0/inMente-2.10.0.apk)

- **연구실 장비 예약을 inMente에서** — 일정 화면 위 오른쪽의 [연구실 예약](설정 → 연구실 예약에도 있어요)을 누르면 연구실 예약 웹판이 따로 뜨는 창으로 열려요. 예약 · 고치기 · 취소 · 알림 설정은 웹판에서 하던 그대로 그 창에서 해요. 처음 한 번 연구실 구성원 구글 계정으로 로그인하면, 마지막으로 쓴 날부터 30일 동안 로그인이 남아요. 창 크기 · 자리는 다음에 열 때도 그대로예요. 웹판 밖의 링크는 기본 브라우저로 열려요. 폰에서는 크롬으로 열려요(크롬 메뉴 → 홈 화면에 추가를 하면 앱처럼 열 수 있어요).
- **주간 보고 AI 초안 — 새로 쓴 글이 이제 반영돼요** — 이번 보고 기간에 새로 만든 노트 · 기록이 [바뀐 곳]에 "+0줄"로만 보이고, 골라도 AI에게 내용이 가지 않았어요(새로 쓰고 다시 고치지 않은 노트는 목록에서 아예 빠졌어요). 이제 "새로 생김"으로 보이고 글 전체가 AI에게 가요. 자주 고쳐서 서버에 기간 시작 때의 판이 남아 있지 않은 글도 "이 기간에 고침"으로 보이고 글 전체를 보내요.
<!-- INMENTE_RELEASE:2.10.0:END -->

<!-- INMENTE_RELEASE:2.9.0:START -->
### inMente 2.9.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.9.0/inMente-Setup-2.9.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.9.0/inMente-2.9.0.apk)

- **그림 이름 · 형식에 상관없이 폰으로** — 전에는 앱이 붙여 넣으며 지은 이름(64자리)의 png · jpg · webp만 동기화돼서, 노션에서 옮겨 오거나 탐색기로 직접 넣은 그림(예: 삼성전기 연구일지 CB1 결과 그림)과 gif는 PC에만 있었어요. 이제 vault 안의 jpg · jpeg · png · webp · gif는 이름 · 폴더에 상관없이 주고받고, 노트가 이름만 적어도(![[그림.png]]) 그 그림을 폰으로 받아요. 같은 자리에 기기마다 다른 그림이 있으면 덮지 않아요. 안 쓰는 그림 자동 정리는 지금처럼 앱이 지은 이름의 그림만 해요. ※ 서버 함수 inmente-r2를 한 번 다시 배포해야 해요.
- **주간 보고 AI 초안이 결론을 써요** — 연구실의 주간 보고 지침(교수님의 목적 · 쓰는 법)을 AI에게 함께 주고, 그 주에 한 일을 늘어놓는 대신 결과가 뜻하는 결론을 앞에 쓰게 했어요: 요약은 핵심 메시지 1~2줄, 연구 경과는 결론과 그걸 받치는 최소한의 결과, 다음주 목표는 이번 결론에서 따라 나오는 계획. 해석이 적혀 있지 않으면 데이터가 분명히 말하는 것만 조심스럽게 쓰고, 아직 결론이 없으면 남은 물음으로 적어요.
- **폰에서 굴리면 위쪽 칸 접기** — 노트 · 필기 노트 · 기록 표 기록 · 할 일 메모를 폰에서 아래로 굴리면 제목 줄만 남기고 보기 · 저장 단추, 날짜 · 태그 칸, 서식 단추를 접어 글을 넓게 봐요. 위로 조금 굴리면 다시 나와요.
<!-- INMENTE_RELEASE:2.9.0:END -->

<!-- INMENTE_RELEASE:2.8.0:START -->
### inMente 2.8.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.8.0/inMente-Setup-2.8.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.8.0/inMente-2.8.0.apk)

- **주간 보고 AI 초안 — 기록 표의 기록이 하나하나 보여요** — 전에는 기록 표(연구일지)가 달마다 파일 하나라 목록에 '2026-10'처럼 파일 이름만 나왔어요. 이제 그 안의 기록 하나하나가 제목 · 날짜 · 표 이름과 함께 보이고, 보고 기간과 날짜가 겹치는 기록과 이 기간에 새로 쓰거나 고친 기록을 모아요.
- **쓸모없는 것은 빼요** — 기록 표의 「지운 기록」, 동기화 충돌 사본(conflicts 폴더 · '(inMente 사본 …)'), 「지운 목표」는 목록에 나오지 않아요. 글이 기간 시작 때와 똑같은 노트(앞부분 정보만 바뀐 것 포함)도 빼요.
- **무엇이 바뀌었는지 보기** — 목록의 [바뀐 곳]을 누르면 기간이 시작할 때의 글과 지금 글을 줄마다 견주어(− 빠진 줄 · + 더한 줄) 보여 줘요. 목록에도 '+3줄 −1줄' · '새로 생김'이 붙고, AI에게는 기간 전부터 있던 글의 바뀐 곳만 보내 이번 주에 한 일에 집중해요. 옛 글은 동기화 서버가 파일마다 남겨 둔 최근 10개 판에서 읽어요 — 서버에 SQL 0006을 한 번 붙여 넣어야 해요(안 넣으면 전처럼 고친 때로만 모아요).
<!-- INMENTE_RELEASE:2.8.0:END -->

<!-- INMENTE_RELEASE:2.7.2:START -->
### inMente 2.7.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.7.2/inMente-Setup-2.7.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.7.2/inMente-2.7.2.apk)

- **긴 글에서 칠 때 늦던 것 — 기록 표 · 할 일 메모 · 노트 나란히 보기** — 글자 하나 칠 때마다 오른쪽 읽기 화면 전체(표 · 수식 포함)를 다시 그리고, 글 전체를 다시 읽어 그림을 찾고 있었어요. 이제 치다가 잠깐(0.2초) 멈췄을 때만 읽기 화면을 다시 그려요. 잰 결과(긴 기록 하나): 나란히 보기 한 글자 236ms → 2ms · 편집 37ms → 3ms, 노트 나란히 보기 100ms → 17ms. 읽기 쪽에서 체크박스 · 접기를 누른 것은 기다리지 않고 바로 보여요.
- **실험 기록 칸** — 수식이 든 칸을 고칠 때 아래 미리 보기도 멈췄을 때만 다시 그리고, 한 칸을 고쳐도 다른 칸은 다시 그리지 않아요. 사진 설명을 칠 때도 그림을 다시 찾지 않아요.
- **찾기 칸** — 샘플 목록 찾기 · 홈 바로가기 고르기 · 할 일 찾기 · AI 초안의 기간 밖 찾기가 글자마다 목록 전체를 다시 거르지 않고 한 박자 뒤에 걸러요.
- **할 일 칸에도 화살표** — 할 일 제목 · 개요 · 장소, 할 일 더하기 칸, 이번 주 할 일, 목표 더하기 · 고치기에서 `->` `<-` `<->` `=>` `<=>`를 치면 → ← ↔ ⇒ ⇔로 바뀌어요(실험 기록 칸과 같게).
<!-- INMENTE_RELEASE:2.7.2:END -->

<!-- INMENTE_RELEASE:2.7.1:START -->
### inMente 2.7.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.7.1/inMente-Setup-2.7.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.7.1/inMente-2.7.1.apk)

- **주간 보고 AI 초안 — 기간 밖에서도 고르기** — 목록 아래 [기간 밖에서 더하기]에 노트 · 실험 기록 이름을 치면, 보고 기간이 아닌 것도 찾아서 AI에게 보낼 것에 더해요.
- **한꺼번에 바뀐 노트는 빼 두기** — 노션에서 옮겨 오거나 동기화로 같은 시간에 수십 개가 함께 바뀐 노트는 '고친 노트'로 세지 않고, 빼 둔 채 접어 보여 줘요(필요하면 펼쳐 골라요). 날짜는 기간 밖인데 고친 때만 기간 안인 실험 기록도 빼 둔 채로 까닭과 함께 보여요.
<!-- INMENTE_RELEASE:2.7.1:END -->

<!-- INMENTE_RELEASE:2.7.0:START -->
### inMente 2.7.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.7.0/inMente-Setup-2.7.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.7.0/inMente-2.7.0.apk)

- **주간 보고 AI 초안** — 이번 주 보고를 고치는 화면 위 [AI 초안]을 누르면, 보고 기간에 쓴 실험 기록 · 고친 노트 · 필기 · 끝낸 할 일을 모아 목록으로 보여 줘요. 보낼 것만 고르고 [초안 쓰기]를 누르면 보고의 비어 있는 칸(요약 · 이번주 목표 · 연구 경과(프로젝트별) · 다음주 목표)만 채워요. 이미 쓴 칸은 그대로이고, 마음에 안 들면 Ctrl+Z로 한 번에 되돌려요. PC에서 AI 연결이 있을 때만 보여요.
- **긴 필기 노트에서 칠 때 늦던 것** — 한 글자 칠 때마다 노트 전체를 다시 읽어 그림 · 끼운 노트를 찾고 있었어요(30쪽쯤이면 한 글자에 그 일만 절반 넘게). 이제 치다가 잠깐 멈췄을 때만 찾아요. 잰 결과 24쪽 노트에서 한 글자 시간이 약 1/5로 줄었어요. 닫혀 있는 [단축키 · 문법] 창도 더는 글자마다 다시 그리지 않아요.
- **탭을 끌어 순서 바꾸기** — 노트 탭을 마우스로 잡아 끌면 순서가 바뀌어요(전에도 있었지만 PC 앱에서는 끌기가 먹지 않았어요).
- **알림이 저절로 사라져요** — PDF 형광펜 · 도형 알림, 노트 위 알림(되살렸어요 · 사본으로 저장했어요 · 다른 곳에서 바뀌었어요 · 문제가 생겼어요), 주간 보고 · 행정 · 휴지통 알림도 5초 뒤 사라져요(마우스를 올려 두면 기다려요). 무엇을 할지 골라야 하는 알림은 그대로 남아요.
<!-- INMENTE_RELEASE:2.7.0:END -->

<!-- INMENTE_RELEASE:2.6.1:START -->
### inMente 2.6.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.6.1/inMente-Setup-2.6.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.6.1/inMente-2.6.1.apk)

- **탭을 오갈 때 새로 불러오지 않아요** — 전에는 탭을 바꿀 때마다 노트를 처음부터 다시 읽고 그려서(필기 노트는 쪽 나누기까지) 긴 노트는 늦게 뜨고 보던 자리를 잃었어요. 이제 최근에 본 탭 5개는 그린 채 숨겨 두었다가 그대로 보여 줘요 — 탭 전환이 바로 되고, 굴린 자리 · 고른 곳 · 보기(읽기 · 나란히 · 편집)도 그대로예요. 오래 안 본 탭은 메모리를 아끼려고 지금처럼 다시 불러와요. 숨겨 둔 사이 다른 곳에서 파일이 바뀌었으면 돌아올 때 새 내용으로 바꿔요(저장 안 한 편집이 있으면 알리기만 해요).
<!-- INMENTE_RELEASE:2.6.1:END -->

<!-- INMENTE_RELEASE:2.6.0:START -->
### inMente 2.6.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.6.0/inMente-Setup-2.6.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.6.0/inMente-2.6.0.apk)

- **PDF에 도형 그리기** — PDF 보기에서 Ctrl+끌기로 사각형 · 둥근 사각형 · 타원 · 원 · 자유 도형을 그려요(테두리만). 놓으면 그 자리에서 PDF 파일에 적혀 다른 PDF 앱에서도 보여요. 도형 종류와 색(빨강 · 파랑 · 초록 · 주황 · 보라)은 PDF 도구 막대에서 고르고 기억해요. 지울 때는 도형 위에서 우클릭 → [도형 지우기].
- **필기 노트 — 글머리 항목에서 한글이 안 보이던 것** — 항목 글 맨 앞(점 바로 뒤)에서 한글을 칠 때 조합 중인 글자가 보이지 않던 것을 고쳤어요.
- **탭을 오갈 때 보던 자리 그대로** — 필기 노트(읽기 · 나란히 · 편집)와 노트 편집 보기에서 다른 탭에 갔다 오면 맨 위로 돌아가던 것을 고쳤어요. 고치지 않고 읽기만 한 노트도 그 자리로 돌아와요.
- **탭 줄 오른쪽 끝의 스크롤바** — 노트 탭 줄 오른쪽 끝에 쓸데없는 세로 스크롤바가 보이던 것을 없앴어요.
- **필기 노트 수식 크기(inLoco 6.4.2)** — 블록 수식(`$$…$$`)은 1.2배로 크게, 단보다 길면 본문 크기까지 줄이고 그래도 넘치면 다음 줄로(쪽에 가로 스크롤 막대 없음) · 글 속 수식은 본문 글자와 같은 크기로.
- **필기 노트 편집(inLoco 6.4.1)** — 빈 줄에서 Enter를 치면 빈 줄 한 칸이 남아요 · 쪽 끝에서 → · ↓가 나누기 줄로 가지 않고 다음 쪽 글로 · 줄 끝 오른쪽 · 블록 사이 빈 곳을 누르면 그 줄에 커서가 가요(단 끝에 새 줄이 생기지 않게).
- **지운 그림이 다시 생기던 것** — 노트 본문을 바꾸고 옛 그림을 지워도, 휴지통에 들어 있는 옛 노트가 그 그림을 쓴다고 보고 동기화가 서버에서 다시 받아 왔어요. 이제 휴지통 · 숨긴 폴더의 노트는 그림을 쓰는 노트로 세지 않아요(안 쓰는 그림 찾기에도 나와요 · 휴지통의 노트를 되살리면 그 그림은 다음 동기화에 다시 받아요).
<!-- INMENTE_RELEASE:2.6.0:END -->

<!-- INMENTE_RELEASE:2.5.1:START -->
### inMente 2.5.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.5.1/inMente-Setup-2.5.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.5.1/inMente-2.5.1.apk)

- **동기화가 끝나지 않던 것** — PC와 폰에서 폴더 이름의 대소문자만 다르면(예: `Lecture notes` · `lecture notes`), 두 기기가 맞출 때마다 서로 상대 이름의 파일을 지우고 제 이름으로 다시 올리며 같은 파일을 휴지통에 쌓았어요. 그림도 맞출 때마다 같은 것을 다시 받았어요("맞추는 중…"이 한참 걸리던 까닭). 이제 대소문자만 다른 이름은 한 파일로 맞추고, 서버에 남은 다른 이름은 정리해요(내용이 다르면 충돌 사본으로 남긴 뒤). 이 기기 파일은 버리지 않아요.
- **대소문자 충돌 알림** — 위 경우에 뜨던 "대소문자만 다른 이름이 둘 있어요" 알림이 더는 뜨지 않아요. 한 기기 안에 대소문자만 다른 파일이 정말 둘 있을 때만 알려요.
- **PC와 폰을 모두 2.5.1로 올려 주세요.** 한쪽만 올려도 되풀이는 멈추지만, 둘 다 올려야 서버 정리까지 끝나요.
<!-- INMENTE_RELEASE:2.5.1:END -->

<!-- INMENTE_RELEASE:2.5.0:START -->
### inMente 2.5.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.5.0/inMente-Setup-2.5.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.5.0/inMente-2.5.0.apk)

- **인용 · 콜아웃 안에서도 접기** — `> - {toggle:close} 제목`처럼 인용 · 콜아웃 안에 둔 접기가 이제 접히고, 단추로 열고 닫을 수 있어요(노션에서 가져온 콜아웃 안 토글).
- **편집 보기에서 원문으로 바뀌는 범위** — 번호 목록 항목마다 콜아웃이 붙은 곳에서, 한 곳만 고치려 해도 절 전체가 원문으로 바뀌던 것을 고쳤어요. 이제 커서를 둔 항목이나 콜아웃만 원문으로 보여요.
- **필기 노트** — 쪽 화면의 접기 단추를 누르면 열고 닫혀요(전에는 눌러도 그대로였어요). 인용 · 콜아웃은 쪽 위에서 바로 고치지 않고 아래 상자에서 고쳐요(고칠 때 쪽이 저절로 다시 흐르던 것).
- **폰에서 괜히 묻던 할 일 합치기** — 위젯 [↻]로 할 일을 맞춘 뒤 PC에서 할 일을 체크하면, 폰 앱을 열었을 때 "양쪽이 다름 · 미완료 → 완료"처럼 합칠지 물었어요. 폰에서는 고친 게 없는데도요. 이제 그런 경우에는 묻지 않고 서버 쪽을 그대로 받아요.
- **`<->`가 `<→`로 보이던 것** — 실험 기록의 표 칸 등에 `<->`를 적으면 글꼴이 `->`만 화살표로 이어 그려 `<→`처럼 보였어요. 적은 글은 그대로였어요. 이제 앱 어디서나 적은 그대로 보여요(읽기 화면은 ↔로 그려요).
- **샘플 고르기에서 이미 쓴 샘플 구분** — 실험 기록에서 [샘플 더하기]를 누르면, 다른 기록이 이미 쓴 샘플은 샘플 탭의 '사용 완료'와 같은 색 점으로, 안 쓴 샘플은 '보관' 색 점으로 보여요.
- **프로젝트 화면 알림이 저절로 사라져요** — "페이지를 vault 휴지통으로 옮겼어요" 같은 알림이 [닫기]를 누르기 전까지 남아 있던 것을 다른 화면처럼 잠시 뒤 걷히게 했어요(마우스를 올려 두면 기다려요).
<!-- INMENTE_RELEASE:2.5.0:END -->

<!-- INMENTE_RELEASE:2.4.3:START -->
### inMente 2.4.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.4.3/inMente-Setup-2.4.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.4.3/inMente-2.4.3.apk)

- **편집 칸에서 다음 찾기 이동** — 나란히 보기 · 편집 보기의 편집 칸에서 다음 찾기를 누르면 어떤 곳은 그 자리로 가고 어떤 곳은 맨 위나 엉뚱한 곳으로 가던 것을 고쳤어요. 긴 노트일수록 심했어요. 이제 찾은 곳이 늘 편집 칸 위쪽 40% 높이에 와요.
- **필기 노트 편집 보기** — 쪽 위에서 글 덩어리를 열어 둔 채 다음 찾기를 누르면 열어 둔 덩어리 쪽으로 되돌아가던 것도 고쳤어요.
<!-- INMENTE_RELEASE:2.4.3:END -->

<!-- INMENTE_RELEASE:2.4.2:START -->
### inMente 2.4.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.4.2/inMente-Setup-2.4.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.4.2/inMente-2.4.2.apk)

- **필기 노트에서 찾기 칠하기** — 필기 노트 쪽 화면에는 찾은 곳이 칠해지지 않던(찾은 수만 나오던) 것을 고쳤어요. `[^`처럼 각주를 찾으면 쪽의 각주 숫자를 칠해요(`[^3]`처럼 번호까지 쓰면 그 각주만). 일반 노트 읽기 화면에서도 같아요.
- **다음 찾기로 이동** — 필기 노트에서 다음 찾기를 눌러도 쪽이 그 자리로 가지 않거나 엉뚱한 곳으로 가던 것을 고쳤어요(편집 · 나란히 · 읽기 모두).
- **지금 찾은 곳 표시** — 나란히 보기에서 편집 쪽의 지금 찾은 곳이 읽기 쪽에서도 주황색으로 보여요. 원문에는 있어도 화면에 안 보이는 글(링크 주소 · 감춘 기호 · 접힌 곳)이 있어 두 쪽의 찾은 수가 다를 수 있어요.
<!-- INMENTE_RELEASE:2.4.2:END -->

<!-- INMENTE_RELEASE:2.4.1:START -->
### inMente 2.4.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.4.1/inMente-Setup-2.4.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.4.1/inMente-2.4.1.apk)

- **필기 노트 — 여러 덩어리에 걸쳐 고르기** — 글머리 항목 여러 개나 문단 여러 개에 걸쳐 끌어 고르면 중간에 끊기던 것을 고쳤어요. 끌다가 지금 고치는 덩어리 밖으로 나가면 같은 단의 다음 덩어리까지 묶어서 열려 고른 곳이 이어져요. Shift+↑↓ · Shift+Ctrl+Home/End로도 돼요. 단 · 쪽이 바뀌는 곳과 수식 · 표 · 그림 상자 앞에서는 멈춰요. (inLoco 6.3.5와 같은 고침)
<!-- INMENTE_RELEASE:2.4.1:END -->

<!-- INMENTE_RELEASE:2.4.0:START -->
### inMente 2.4.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.4.0/inMente-Setup-2.4.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.4.0/inMente-2.4.0.apk)

- **테마** — 설정 → 화면 → 테마에서 밝기(밝게 · 어둡게 · 기기 따라) · 바탕색 · 강조색을 골라요. 바탕은 고른 것(흰색 · 따뜻한 회색 · 종이 · 하늘 · 민트 / 숯 · 검정 · 남색)이나 직접 고른 색, 강조색도 직접 고를 수 있어요. 기본 바탕은 이제 흰색이에요.
- **노트에서 앱 화면으로 가는 링크** — `[[@주간 보고]]` · `[[@일정]]`처럼 @ 뒤에 화면 이름을 쓰면 그 화면으로 가요. `[[`를 치면 맨 앞에 앱 화면들이 보여요.
- **[[삼성전기]]처럼 이름만 써도 프로젝트로** — 앱이 만드는 목표 파일(일정 → 목표)과 프로젝트 대표 노트의 이름이 겹쳐 경로를 다 적어야 했던 것을 고쳤어요. 이름만 쓰면 프로젝트 대표 노트로 가요.
- **필기 노트 글머리에서 한글이 안 보이던 것** — 글머리(•) 바로 뒤 빈 항목에서 한글을 치면 조합 중인 글자가 보이지 않던(투명해지던) 것을 고쳤어요.
- **표 이름** — 표 설명 노트 맨 위 정보 칸의 제목(title)을 고치면 표 이름도 바뀌어요.
- **지운 폴더가 다시 생기던 것** — 노트를 다른 폴더로 옮긴 뒤 옛 폴더를 지워도, 그림 동기화가 서버에 남은 옛 자리 사본을 옛 폴더로 다시 받아 와 폴더가 되살아났어요. 이제 노트 옆 제자리 그림만 받아요. 이미 받아 온 떠돌이 사본은 설정 → 안 쓰는 그림 [찾기]에 보여요.
<!-- INMENTE_RELEASE:2.4.0:END -->

<!-- INMENTE_RELEASE:2.3.2:START -->
### inMente 2.3.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.3.2/inMente-Setup-2.3.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.3.2/inMente-2.3.2.apk)

- **기록 표를 크게** — 페이지 안 표와 표 화면 모두 글자를 본문과 같은 크기로, 줄 높이를 넉넉하게 키웠어요(태그 · 날짜도 함께).
- **본문 없는 기록의 점(·)을 뺐어요** — 표 이름 앞의 점은 '본문이 없는 기록'이라는 표시였는데 뜻을 알기 어려웠어요. 이제 본문이 있는 기록에만 📄가 붙어요.
<!-- INMENTE_RELEASE:2.3.2:END -->

<!-- INMENTE_RELEASE:2.3.1:START -->
### inMente 2.3.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.3.1/inMente-Setup-2.3.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.3.1/inMente-2.3.1.apk)

- **폰 위젯 [↻]가 앱을 띄우지 않아요** — 위젯의 [↻]를 누르면 앱 화면이 잠깐 열렸다 닫히던 것을 없앴어요. 앱이 뒤에 떠 있으면 그 앱이, 꺼져 있으면 보이지 않는 곳에서 할 일만 서버와 맞추고 위젯을 새로 그려요(앱과 같은 동기화 코드). 맞추지 못하면 위젯에 까닭을 잠깐 보여요(인터넷 · 로그인 등).
- **편집기 스크롤바 끌기** — 긴 노트에서 스크롤바를 잡고 끌면 문서가 마우스를 못 따라가던(끝까지 내려도 중간쯤에 머물던) 것을 고쳤어요. 화면 밖 내용의 높이를 미리 맞게 재 두고, 막대를 끄는 동안 마우스 움직임을 놓치지 않아요(편집 · 나란히 보기 모두). (inLoco 6.3.4와 같은 고침)
<!-- INMENTE_RELEASE:2.3.1:END -->

<!-- INMENTE_RELEASE:2.3.0:START -->
### inMente 2.3.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.3.0/inMente-Setup-2.3.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.3.0/inMente-2.3.0.apk)

- **프로젝트는 이제 페이지만** — [+ 새 폴더]를 없앴어요. 어느 페이지에서든 [+ 하위 페이지]로 그 안에 페이지를 만들어요. 첫 페이지 · 하위 페이지 모두 같은 화면(표지 · 아이콘 · 제목 · 본문 · 하위 페이지 카드)이고, [✎ 페이지 고치기]로 고쳐요. 페이지마다 아이콘 · 표지를 넣을 수 있고 [페이지 지우기]로 휴지통에 옮겨요.
- **홈도 같은 페이지 모양** — 홈 글이 프로젝트 페이지처럼 보여요(아이콘 · 표지 · [✎ 페이지 고치기]). 홈에서 프로젝트 링크를 누르면 그 글 파일이 아니라 프로젝트의 그 페이지가 열려요.
- **기록 표는 글 속에 한 번만** — 페이지 아래에 표를 또 늘어놓던 '기록 표' 칸을 없앴어요(같은 표가 두 번 · 다른 차례로 보이던 것). [+ 기록 표]를 누르면 그 페이지 글 끝에 표가 들어가 페이지와 고치기 화면에서 같은 자리에 보여요. 글에 없는 표는 하위 페이지 카드에 📊로 보여요.
- **실험 기록 연결 표** — 기록 표를 만들 때 [실험 기록 연결]을 고르고 프로젝트를 고르면, 그 프로젝트의 실험 기록(실험 페이지에서 쓰는 것)이 표의 줄로 그대로 보여요. 줄이나 [+ 새 기록]을 누르면 실험 페이지의 그 기록으로 가요.
- **프로젝트 차례** — 프로젝트 창의 [↑ · ↓]로 차례를 바꿔요. 갤러리와 왼쪽 목록이 그 차례로 보여요.
- **접는 제목 · 스크롤** — 페이지의 접는 제목이 안 열리던 것, 제목을 접고 펼 때 화면이 튀었다 돌아오던 것, 편집 · 나란히 · 읽기를 바꿀 때 보던 자리를 잃던 것, 편집 보기에서 접힌 제목 아래 그림이 '이미지 없음'으로 나오던 것을 고쳤어요.
<!-- INMENTE_RELEASE:2.3.0:END -->

<!-- INMENTE_RELEASE:2.2.2:START -->
### inMente 2.2.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.2.2/inMente-Setup-2.2.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.2.2/inMente-2.2.2.apk)

- **필기 노트 스크롤** — 마지막 쪽 뒤로 빈 화면이 한참 더 스크롤되던 것을 고쳤어요. 편집 · 나란히 · 읽기를 바꿀 때 보던 쪽이 그대로 남아요(나란히에서 엉뚱한 쪽이나 빈 곳으로 튀던 것). (inLoco 6.3.2와 같은 고침)
- **필기 노트 글머리 줄** — 글머리(•) 줄에서 Enter를 치면 쪽 전체를 다시 그려 느려지던 것, Enter 바로 뒤 빈 항목에서 한글이 점 앞에 들어가 안 쳐지던 것을 고쳤어요. (inLoco 6.3.2와 같은 고침)
- **폴더 = 페이지** — 폴더 안에 폴더와 같은 이름의 노트가 있으면(노션에서 옮긴 페이지의 본문) 따로 보이지 않고, 폴더를 열면 맨 위에 그 글이 보여요. [✎ 페이지 고치기]로 고쳐요. '아이디어 정리 안에 또 아이디어 정리'처럼 보이던 것을 없앴어요(프로젝트 · 파일탐색기 모두). (2.2.1)
<!-- INMENTE_RELEASE:2.2.2:END -->

<!-- INMENTE_RELEASE:2.2.0:START -->
### inMente 2.2.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.2.0/inMente-Setup-2.2.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.2.0/inMente-2.2.0.apk)

- **표 페이지와 {{표}}** — 기록 표마다 표와 같은 이름의 '표 페이지'가 있어요. `[[표 이름]]`은 그 표 페이지로 가는 링크(누르면 표가 열려요), `{{표 이름}}`은 줄에 그것만 쓰면 그 자리에 표를 그려요(최근 기록 · [+ 새 기록] · [모두 보기] — 노션 페이지 안 표처럼). `{{`를 치면 표 목록이 떠요. 새로 만든 표도 표 페이지가 함께 생겨요.
- **파일탐색기에서도 기록 표** — 나무에 '📊 표 이름' 한 줄로 보이고(달 파일은 숨김), 누르면 표 화면 · 기록 하나가 열려요. 표 페이지에 적은 글은 표 위에 설명으로 보이고 [✎ 표 설명 고치기]로 고쳐요.
- **뒤로 가기는 늘 바로 앞 화면으로** — 프로젝트의 표 → 기록에 들어갔다가 마우스 뒤로 가기(폰은 뒤로 가기)를 누르면 표로, 한 번 더 누르면 그 앞 화면으로 가요. 다른 페이지에 다녀와도 보던 화면으로 돌아와요. 앞으로 가기도 같아요.
- **프로젝트 이름 고치기** — 프로젝트 페이지 제목 옆 [✎ 이름]에서 **짧은 이름**(크게 보이는 이름 · 예: LEA)과 **본 제목**(그 아래 작게 보이는 원래 긴 제목)을 둘 다 고쳐요. 짧은 이름을 바꾸면 무엇이 함께 바뀌는지 먼저 보여 주고, 바꿔도 본 제목은 그대로 남아요. 프로젝트를 고르는 칸에는 짧은 이름이 먼저 보여요.
- **메뉴 순서 바꾸기** — 설정 → 화면 → 메뉴 순서에서 위 · 아래로 옮겨요. 기본은 홈 · 일정 · 주간 보고 · 프로젝트 · 실험 · 행정 · 파일탐색기예요.
- **폰 홈 화면** — 아래로 스크롤이 안 돼 달력 · 홈 노트가 잘리던 것을 고쳤고, 바로가기는 작은 한 줄 칸으로 줄였어요.
- **동기화** — '한꺼번에 많이 지움'으로 노트 동기화가 멈춘 동안 할 일 동기화까지 저절로 멈추던 것을 고쳤어요. 이제 멈춘 쪽만 확인을 기다리고 다른 쪽은 계속 맞춰요.
- **프로젝트 창** — 프로젝트 페이지의 [관리]가 따로 뜨는 창으로 열려요.
<!-- INMENTE_RELEASE:2.2.0:END -->

<!-- INMENTE_RELEASE:2.1.1:START -->
### inMente 2.1.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.1.1/inMente-Setup-2.1.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.1.1/inMente-2.1.1.apk)

- **기록 표로 가는 링크** — 페이지 글의 `[[연구일지 (LEA)]]`처럼 기록 표 이름으로 건 링크를 누르면 그 표가 바로 열려요(노션에서 옮긴 표 자리 노트 대신).
- **프로젝트 부제** — 보이는 이름을 정하지 않은 프로젝트는 대표 노트 맨 위 제목(예: LEA (Lithium-Electrode Assembly))을 페이지 · 갤러리 카드의 부제로 보여요.
<!-- INMENTE_RELEASE:2.1.1:END -->

<!-- INMENTE_RELEASE:2.1.0:START -->
### inMente 2.1.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.1.0/inMente-Setup-2.1.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.1.0/inMente-2.1.0.apk)

- **프로젝트 갤러리** — 프로젝트 페이지를 열면 가운데에 프로젝트 카드가 깔려요(표지 · 아이콘 · 이름 · 문서 · 기록 표 · 실험 수). 카드를 누르면 그 프로젝트로, 마지막 카드로 새 프로젝트를 더해요.
- **노션 같은 프로젝트 페이지** — 맨 위에 표지 · 아이콘 · 이름, 그 아래 대표 노트 내용이 읽기 모양으로 보이고, 하위 페이지 · 폴더가 카드로, 기록 표는 최근 기록 다섯 줄이 바로 보여요([+ 새 기록] · [모두 보기]). 맨 아래에는 그 프로젝트의 최근 실험 기록.
- **페이지 꾸미기** — 아이콘을 눌러 바꾸고, [표지 넣기]로 그림을 표지로 써요(빼기도 돼요). [페이지 고치기]로 대표 노트를 고쳐요.
- **폴더도 페이지처럼** — 폴더 카드를 누르면 그 폴더 페이지(안의 페이지 카드 · 기록 표). [+ 새 페이지] · [+ 새 폴더] · [+ 새 기록 표]는 지금 보는 페이지 안에 만들고, [폴더 지우기]는 확인 뒤 휴지통으로.
- **왼쪽 칸은 좁게 · 접기** — 모든 프로젝트로 가기 · 프로젝트 바꾸기 · 페이지 나무만 남겼고, ‹ 단추로 접어 가운데를 넓게 쓸 수 있어요. 폰은 왼쪽 칸 없이 페이지만.
- **고침** — 홈 화면 시험 하나가 가끔 실패하던 것.
<!-- INMENTE_RELEASE:2.1.0:END -->

<!-- INMENTE_RELEASE:2.0.0:START -->
### inMente 2.0.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v2.0.0/inMente-Setup-2.0.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v2.0.0/inMente-2.0.0.apk)

- **새 페이지 '프로젝트'** — 연구 주제마다 대표 노트 · 문서 · 기록 표를 한곳에 모아 봐요. 왼쪽 메뉴의 🧭 프로젝트에서 프로젝트를 고르면 그 대표 노트가 열리고, 대표 노트는 그림 · 표 · 링크로 마음대로 꾸밀 수 있어요.
- **프로젝트 더하기 · 관리** — [새 프로젝트]로 이름과 색을 정해 언제든 더하고, [관리]에서 색 · 이름 바꾸기 · 지우기를 해요. 이름을 바꾸면 그 프로젝트의 문서 폴더도 함께 옮겨져요. 실험 기록의 프로젝트와 같은 목록이에요.
- **기록 표(연구일지)** — 노션의 데이터베이스처럼 표로 보고, 줄을 누르면 그 기록 한 장이 열려요(제목 · 날짜 · 끝 날 · 태그 · 본문, 저절로 저장). 날짜 · 이름 · 태그로 정렬하고 태그로 거를 수 있어요. 저장은 달마다 한 파일(`2026-10.md`)에 기록을 차례로 적고, 기록과 기록 사이는 `## ^이름표 날짜 · 제목` 줄로 갈라요 — 본문에 구분선(`---`)을 써도 섞이지 않아요.
- **기록 지우기는 되돌릴 수 있게** — 지운 기록은 그 기록 표 폴더의 `지운 기록.md`에 원문째 남아요. 표를 지우면 폴더째 휴지통으로 가요.
- **홈 바로가기에 프로젝트** — 홈의 바로가기 카드로 프로젝트를 바로 열 수 있어요.
- **폰 화면** — 폰에서 글자를 크게 해 두면 아래 메뉴 줄 때문에 화면이 오른쪽으로 밀려 잘리던 것을 고쳤어요.
<!-- INMENTE_RELEASE:2.0.0:END -->

<!-- INMENTE_RELEASE:1.12.2:START -->
### inMente 1.12.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.12.2/inMente-Setup-1.12.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.12.2/inMente-1.12.2.apk)

- **처음부터 들여 쓴 목록이 그만큼 깊게 보여요** — 주간 보고처럼 `**summary**` 아래 `  - …`(2칸)로 시작한 목록이 첫 깊이로 그려지던 것을 고쳤어요. 2칸(탭은 한 번)이 한 단계예요.
- **빈 줄 뒤 들여 쓴 목록도 들여쓰기 그대로** — 전에는 빈 줄 다음에 들여 쓴 목록이 오면 들여쓰기를 지우고 맨 바깥 목록으로 그렸어요. 이제 들여 쓴 만큼 깊게 보여요(읽기 화면 · 주간 보고 · 홈 노트 모두). PDF로 내보내기는 그대로예요.
<!-- INMENTE_RELEASE:1.12.2:END -->

<!-- INMENTE_RELEASE:1.12.1:START -->
### inMente 1.12.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.12.1/inMente-Setup-1.12.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.12.1/inMente-1.12.1.apk)

- **홈 할 일이 inMente 모양으로** — 일정 페이지와 같은 둥근 체크 · 하루 카드(오늘 칸 강조) · 카테고리 점으로 바뀌었어요. 할 일 칸은 20% 넓어졌고, 홈 노트 · 바로가기 카드도 같은 둥근 면 모양이에요.
- **파일탐색기 나무 정렬** — 왼쪽 단추 줄 끝의 ⇅로 이름(가 → 하 · 하 → 가) · 고친 날 · 만든 날(새것 · 옛것 먼저)을 골라요. 폴더는 늘 위에 있고, 고른 것은 기억해요.
- **이름을 바꾸면 문서 안 제목도 따라와요** — 노트 첫 줄 `# 이름` · 필기 노트 `# < 이름 >` · 맨 위 정보 title이 옛 이름과 같으면 새 이름으로 바뀌어요(손으로 다르게 적은 제목은 그대로).
- **필기 노트의 PDF 고르기 목록이 이름 차례로** — Lecture 1 · 2 · 3 … 처럼 숫자는 숫자 차례로 나와요.
- **라이브러리의 [이 폴더 한 번에 서지 가져오기]를 뺐어요** — 라이브러리 폴더를 누를 때마다 아래 PDF를 모두 세어 느렸어요. 그 셈과 미분류 목록도 함께 빠지고, 폴더 칸에는 별명 바꾸기 · 라이브러리에서 빼기 · 메모 자리 정하기만 남아요. 서지는 PDF를 열어 하나씩 가져와요.
<!-- INMENTE_RELEASE:1.12.1:END -->

<!-- INMENTE_RELEASE:1.12.0:START -->
### inMente 1.12.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.12.0/inMente-Setup-1.12.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.12.0/inMente-1.12.0.apk)

- **새 기능: 홈** — 왼쪽 메뉴 맨 위에 [홈]이 생겼어요. 처음에 [홈 노트 만들기]를 누르면 vault 맨 위에 `홈.md`가 생기고, 그 노트를 홈에서 바로 읽고 고쳐요. 자주 보는 링크는 그 노트에 표로 적으면 돼요.
- **바로가기 카드** — 홈 맨 위에 노트 · 폴더 · 페이지 바로가기를 카드로 놓아요. [+ 바로가기]로 찾아서 더하고, 카드의 ×로 빼요. 목록은 홈 노트에 적혀 다른 기기에도 따라가요.
- **할 일 보드 · 달력** — 홈 오른쪽에 할 일이 [보드](지난 못한 일 · 오늘 · 다가오는 7일)나 [달력]으로 보여요. 체크하면 바로 끝낸 것으로 적혀요. 더하기 · 고치기는 [일정에서 더하기]로 일정 페이지에서 해요.
- **폰에서 할 일 더할 때 입력 칸이 화면 밖으로 넓어지던 것 고침** — 큰 글자를 쓰는 폰에서 하루 카드의 [+] 입력 칸과 [새 카테고리] 이름 칸이 화면 밖으로 밀려 닫기 단추가 안 보였어요.
<!-- INMENTE_RELEASE:1.12.0:END -->

<!-- INMENTE_RELEASE:1.11.0:START -->
### inMente 1.11.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.11.0/inMente-Setup-1.11.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.11.0/inMente-1.11.0.apk)

- **새 기능: [[ 치면 노트 고르기** — 노트를 쓰다가 `[[`를 치면 노트 목록이 떠요. 이어서 치는 글로 거르고, 고르면 `[[노트 이름]]`이 들어가요. 같은 이름이 여럿이면 폴더까지 넣어요.
- **이 노트를 가리키는 노트** — 다른 노트가 [[링크]]로 이 노트를 가리키면 노트 위에 '이 노트를 가리키는 노트 N개'가 나와요. 눌러 펼치고 이름을 누르면 그 노트로 가요.
- **이름을 바꾸면 링크도 따라 고쳐요** — 이름 바꾸기 · 다른 폴더로 옮기기 창에 고칠 노트가 먼저 보이고, [이 노트를 가리키는 [[링크]]도 고치기]가 켜져 있으면 그 노트들의 링크를 새 이름으로 고쳐요. 고치기 전 모습은 앱에 따로 남겨 둬요.
- **다른 노트 끼워 보기** — 한 줄에 `![[노트 이름]]`만 쓰면 읽기 화면에 그 노트 내용이 상자로 보여요. 상자 제목을 누르면 그 노트가 열려요.
- **폴더 [타일 | 자세히 | 보드]** — 폴더를 고르면 보이는 화면에서 바꿔요. [자세히]는 표(이름 · 종류 · 만든 날 · 고친 날 · 상태 · 태그 — 칸 이름을 누르면 정렬), [보드]는 상태마다 칸으로 나눠 보여요. 상태 · 태그는 칸에서 바로 고치고, 보드에서는 카드를 다른 칸으로 끌어 옮겨요. 논문 · 자료 메모의 상태는 읽기 상태예요.
<!-- INMENTE_RELEASE:1.11.0:END -->

<!-- INMENTE_RELEASE:1.10.0:START -->
### inMente 1.10.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.10.0/inMente-Setup-1.10.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.10.0/inMente-1.10.0.apk)

- **새 기능: 필기 노트 쪽 크기** — 필기 노트 위의 [쪽 100%] 단추(예전 '가 100%' 자리)나 Ctrl + / Ctrl − / Ctrl 0, Ctrl + 휠로 쪽을 50~300%로 키우고 줄여요. 화면보다 커지면 옆으로 밀어서 봐요. 글 노트의 글자 크기와는 따로 기억해요.
- **앱을 켤 때 동기화가 안 돌던 것 고침** — 서버가 답하지 않는 요청을 30초 뒤에 끊어요(전에는 하나가 멈추면 그 뒤 자동 동기화가 모두 막혔어요). 설정을 다 읽기 전에 시작한 동기화 때문에 다음 동기화가 빠지던 것도 고쳤어요.
- **실패하면 곧 다시** — 인터넷이 아직 안 잡혔을 때처럼 실패하면 5초 · 15초 · 30초 뒤에 다시 맞춰요. 창으로 돌아오면 10초만 지나도 맞춰요(전에는 2분).
- **로그인이 풀려 있으면 알려 줘요** — 전에는 아무 표시 없이 건너뛰었어요. 설정 → 동기화의 결과 줄에 까닭이 나와요.
- **더 빨라짐** — 바뀌지 않은 파일은 다시 읽지 않고, 노트와 할 일을 함께 맞추고, 파일 읽기가 화면을 붙잡지 않아요. 한쪽이 실패해도 다른 쪽은 끝까지 맞추고, 결과 줄에 어느 쪽이 실패했는지 적어요.
<!-- INMENTE_RELEASE:1.10.0:END -->

<!-- INMENTE_RELEASE:1.9.0:START -->
### inMente 1.9.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.9.0/inMente-Setup-1.9.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.9.0/inMente-1.9.0.apk)

- **새 기능: 한 필기 노트에 PDF 여럿** — 필기 노트를 연 채로 라이브러리 PDF를 오른쪽 단추로 눌러 [지금 연 필기 노트에 더하기]. 노트 위 PDF 띠에서 볼 PDF를 고르고, PDF마다 [잇기 끊기]가 따로예요. 노트를 열면 마지막에 본 PDF가 옆에 열려요.
- **한 PDF에 필기 노트 여럿** — 같은 강의 자료로 필기 노트를 몇 개든 만들 수 있어요. PDF 메뉴에 [필기 노트 열기: 이름]이 노트마다 나와요.
- **PDF 화면에서 바로** — 라이브러리에서 PDF를 고르면 보이는 화면에 [필기 노트 만들기] · [필기 노트 열기]가 있어요(전에는 오른쪽 단추 메뉴에만 있었어요).
- 필기 노트에 넣는 인용 · 영역 그림의 쪽 링크에 PDF 이름이 붙고(`3주차 p. 12`), 누르면 그 PDF의 그 쪽으로 가요. PDF를 끊었다 다시 이으면 예전 쪽 링크도 다시 맞아요.
- 라이브러리 별명을 바꾸면 필기 노트에 이은 PDF 위치도 함께 바뀌어요. 1.8.0에서 이은 필기 노트도 그대로 쓸 수 있어요.
<!-- INMENTE_RELEASE:1.9.0:END -->

<!-- INMENTE_RELEASE:1.8.0:START -->
### inMente 1.8.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.8.0/inMente-Setup-1.8.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.8.0/inMente-1.8.0.apk)

- **새 기능: 필기 노트 ↔ PDF** — 라이브러리에서 PDF를 오른쪽 단추로 눌러 [필기 노트 만들기]로 그 PDF와 이은 필기 노트를 만들어요. 이미 메모가 있는 PDF에도 따로 이을 수 있어요([메모 열기] · [필기 노트 열기]가 따로). 열어 둔 필기 노트는 PDF 메뉴의 [지금 연 필기 노트에 잇기]로 잇고, 노트 위 PDF 띠의 [잇기 끊기]로 끊어요(PDF 파일과 노트 내용은 그대로).
- 필기 노트를 열면 이은 PDF가 옆에 같이 열려요(PC — 파일탐색기 설정에서 끌 수 있어요).
- PDF에서 Alt+끌기로 고른 영역은 필기 노트에 단 폭 그림 + 쪽 링크로, 고른 글은 인용 + 쪽 링크로 들어가요 — 고치던 블록 한가운데가 아니라 그 뒤에 따로. PDF에는 형광펜이 칠해져요.
- 필기 노트의 쪽 링크(p. 12)를 누르면 옆 PDF가 그 쪽으로 가요.
<!-- INMENTE_RELEASE:1.8.0:END -->

<!-- INMENTE_RELEASE:1.7.0:START -->
### inMente 1.7.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.7.0/inMente-Setup-1.7.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.7.0/inMente-1.7.0.apk)

- **새 기능: 필기 노트(.inote)** — 파일탐색기 새 노트 칸의 [필기]로 만들어요. A4 쪽에 2단 · 모눈(가로줄 · 빈 종이도), 가운데 노란 띠, 손글씨 느낌 글꼴(푸어스토리 — 고운돋움 · 나눔손글씨 펜 · 개구도)로 왼쪽 단 → 오른쪽 단 → 다음 쪽으로 흘러요. 속은 마크다운이라 수식 · 그림 · 표 · 각주 · 링크가 그대로 되고, 동기화 · 휴지통도 다른 노트와 같아요.
- **쪽 위에서 바로 쓰기** — 편집 보기에서 글 · 목록 · 제목을 누르면 그 자리에서 같은 모양으로 고쳐요(누른 글자에 커서). 수식 · 표 · 그림 · 코드는 그 아래 상자에서 고치고, 더블클릭이나 Alt+Enter로 아무 블록이나 상자로 바꿔요. 빈 곳을 누르면 그 단의 마지막 글 뒤에 새 문단, Esc는 닫기, Ctrl+Enter 다음 단 · Ctrl+Shift+Enter 다음 쪽.
- **색 펜** — Alt+1 보라 · Alt+2 빨강 · Alt+3 분홍 · Alt+4 초록 · Alt+5 노란 형광 상자 · Alt+0 기본색(서식 단추 줄에도). 고른 글은 그 색으로, 안 고르면 그 뒤로 치는 글이 그 색이에요. 펜 색은 파일탐색기 설정에서 바꿔요.
- **나란히 보기** — 왼쪽에서 치는 블록을 오른쪽 쪽에 표시하고 따라가요. 쪽을 우클릭 → [이 위치로 이동]은 그 블록의 글로 정확히 가요.
- **PDF** — 필기 노트는 창 없이 화면의 쪽 그대로 내보내요(쪽 하나 = 한 장, 노트의 쪽 크기, 손글씨 글꼴 포함).
- **폰** — 필기 노트를 단 하나씩 세로로 보여요(글자가 커져 읽기 쉬워요). 쪽 위에서 바로 쓰기도 돼요.
- 고침: 목록 아래 빈 줄 뒤에 들여 쓴 글이 코드 상자로 보이던 것 — 그 항목의 문단으로 보여요. 편집 보기 실시간 렌더링이 `$`만 있는 줄로 감싼 수식 · `:::wide`를 한 덩어리로 그려요.
<!-- INMENTE_RELEASE:1.7.0:END -->

<!-- INMENTE_RELEASE:1.6.4:START -->
### inMente 1.6.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.6.4/inMente-Setup-1.6.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.6.4/inMente-1.6.4.apk)

- **고침: 폰에서 화면이 깨지던 것** — 폰 글자 크기를 키워 두면 행정 건 화면의 글이 겹치고, 할 일 · 실험 기록 화면이 화면보다 넓어져 오른쪽이 잘렸어요. 안의 넓은 것(긴 기록 이름 · 도구 줄)에 맞춰 바깥 칸이 늘던 것을 고치고, 큰 글자에서 칩 · 달력 날짜 칸 · 시각 칸이 넘치던 것도 고쳤어요.
- **고침: 메모에서 같은 특수문자를 여럿 치면(`.....` · `#####` · `;;;;;`) 앞 글자가 투명해지던 것** — 글꼴이 같은 글자를 이어 그리는 기능을 글 고치는 칸에서는 꺼요.
- [이번 주 건너뛰기] 같은 글자 단추가 앱 모양으로 보여요.
<!-- INMENTE_RELEASE:1.6.4:END -->

<!-- INMENTE_RELEASE:1.6.3:START -->
### inMente 1.6.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.6.3/inMente-Setup-1.6.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.6.3/inMente-1.6.3.apk)

- **할 일 메모 사진도 정리해요** — 할 일 메모에서 지운 사진(`inLista/body/attachments`)도 메모를 열 때 · 나갈 때 휴지통으로 옮겨요. 업데이트 뒤 처음 메모를 열면, 예전에 받아 두었지만 어느 메모도 쓰지 않는 사진이 한꺼번에 휴지통으로 갈 수 있어요(휴지통에서 되살릴 수 있어요).
- 할 일 메모 사진 동기화도 어느 메모가 쓰는 사진만 받아요 — 휴지통으로 옮긴 사진이 다시 내려오지 않게요.
<!-- INMENTE_RELEASE:1.6.3:END -->

<!-- INMENTE_RELEASE:1.6.2:START -->
### inMente 1.6.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.6.2/inMente-Setup-1.6.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.6.2/inMente-1.6.2.apk)

- **고침: 지운 사진이 attachments 폴더에 남던 것** — 전에는 그 노트를 보는 동안 지운 사진만, 노트를 나갈 때만 치웠어요(나가기 전에 앱을 끄면 남았어요). 이제 노트 · 실험 기록을 열 때와 나갈 때 그 폴더의 안 쓰는 사진을 휴지통으로 옮겨요. 실험 기록 사진 칸에서 뺀 사진도요. 막 붙인 사진(10분 안)은 건드리지 않아요.
- **PDF 영역 형광펜이 사각형 그대로** — Alt+끌기로 고른 영역의 형광펜이 양옆이 휘어진 모양이었어요. 이제 끈 사각형 크기 그대로, 꼭짓점만 살짝 둥글게 칠해요(다른 PDF 앱에서도 같아요).
<!-- INMENTE_RELEASE:1.6.2:END -->

<!-- INMENTE_RELEASE:1.6.1:START -->
### inMente 1.6.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.6.1/inMente-Setup-1.6.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.6.1/inMente-1.6.1.apk)

- **고침: 실험 기록에서 아래 칸이 좁던 것** — 제목 · 이전 기록 · 쓴 샘플이 위에 고정되고 아래 입력 칸만 따로 굴렀어요. 이제 기록 전체가 함께 굴러요.
- **고침: 폰에서 실험 기록 화면이 화면보다 넓어져 오른쪽이 잘리던 것** — 쓴 샘플 표 · 긴 목표 이름이 화면을 밀어냈어요(폰 글자 크기를 키웠을 때). 이제 화면 폭에 맞고, 표는 칸 안에서 옆으로 밀고, 긴 이름은 '…'로 줄여요.
<!-- INMENTE_RELEASE:1.6.1:END -->

<!-- INMENTE_RELEASE:1.6.0:START -->
### inMente 1.6.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.6.0/inMente-Setup-1.6.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.6.0/inMente-1.6.0.apk)

- **실험 기록에서 C-rate → 이론 전류** — 쓴 샘플 표에 [C-rate] 칸이 생겼어요. 적으면 옆에 이론 전류(= C-rate × 이론 용량, mA)가 나와요. 샘플마다 따로, 율속 시험처럼 여럿은 쉼표로(`0.1, 0.5, 1, 2`). `0.5C` · `C/10`도 돼요. 이론 용량은 샘플 탭의 계산값을 그대로 써요(활물질 질량 × 비용량).
<!-- INMENTE_RELEASE:1.6.0:END -->

<!-- INMENTE_RELEASE:1.5.3:START -->
### inMente 1.5.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.5.3/inMente-Setup-1.5.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.5.3/inMente-1.5.3.apk)

- **고침: 폰 최근 앱 목록에서 inMente가 다시 열리지 않던 것('앱을 열지 못했어요')** — 삼성 보안이 스토어 밖에서 설치한 inMente를 '피싱 위험 앱'으로 보고 최근 앱에서 여는 것을 가로채 다시 띄우는데, inMente의 화면 설정(늘 하나로만 열기)과 부딪혀 시스템이 거절하고 있었어요(폰 기록으로 확인). 이미 떠 있는 화면을 그대로 다시 열도록 바꿨어요. 1.5.0에서 고쳤다고 한 원인(키 막기)은 틀린 짐작이었어요.
- **고침: 위젯 [↻]를 누르면 맞춘 뒤 홈 화면으로 돌아가요** — Android 17에서 앱이 앞에 남던 것.
- 피싱 경고 자체는 삼성 보안이 띄우는 것이라 설치할 때 한 번은 그대로 떠요([허용]을 누르면 돼요).
<!-- INMENTE_RELEASE:1.5.3:END -->

<!-- INMENTE_RELEASE:1.5.2:START -->
### inMente 1.5.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.5.2/inMente-Setup-1.5.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.5.2/inMente-1.5.2.apk)

- **논문 연도: 처음 나온 해 (출판 해)** — 온라인에 먼저 나와 출판 해가 다른 논문은 `2018 (2019)`처럼 보여요(같으면 그 해만). 그래프 카드 · 묶음 카드 · 논문 찾기 · 서지 카드 모두. 이미 만든 메모는 [서지 다시 가져오기]를 누르면 바뀌어요.
- **논문 그래프 화살표를 다시 손봤어요** — 1.5.1에서 바꾼 선 모양(카드 사이로 돌아가기)이 오히려 어정쩡하고 유턴하는 선도 있어 원래 곡선으로 되돌렸어요. 화살촉만 선이 들어오는 방향을 따라 기울어 들어가요.
<!-- INMENTE_RELEASE:1.5.2:END -->

<!-- INMENTE_RELEASE:1.5.1:START -->
### inMente 1.5.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.5.1/inMente-Setup-1.5.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.5.1/inMente-1.5.1.apk)

- **고침: 편집 보기에서 커서가 제멋대로 움직이던 것** — 커서를 옮기면 위아래 문단이 글 모양 ↔ 원문으로 바뀌며 높이가 달라져 커서 줄이 밀렸어요. 이제 커서를 둔 줄은 화면에서 제자리에 있고, 나머지 글이 밀려요.
- **고침: 논문 그래프의 화살표** — 여러 층을 건너뛰는 선이 가운데 카드 뒤로 곧게 지나가 카드 옆에서 나오는 선처럼 보였어요. 이제 선은 카드 사이로 돌아가고, 늘 위 카드의 아랫면에서 나와 아래 카드의 윗면으로 곧게 들어가요(화살촉이 한 점에 겹치지 않아요).
- **고침: 온라인에 먼저 나온 논문의 연도** — 메모의 연도를 인쇄된 해로 적어, 2018년 논문이 '2019년' 논문을 인용한 것처럼 보였어요. 이제 처음 나온 해(가장 이른 날짜)를 적어요. 이미 만든 메모는 [서지 다시 가져오기]를 누르면 고쳐져요.
- **라이브러리 별명에 대문자** — 별명에 영문 대문자도 쓸 수 있어요(예: SDKang-Lab). 한 글자 대문자(C · D 같은 드라이브 글자)와, 다른 라이브러리와 대소문자만 다른 별명은 안 돼요.
<!-- INMENTE_RELEASE:1.5.1:END -->

<!-- INMENTE_RELEASE:1.5.0:START -->
### inMente 1.5.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.5.0/inMente-Setup-1.5.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.5.0/inMente-1.5.0.apk)

- **고침: 폰에서 '피싱 시도 감지' 경고 · 최근 앱 목록에서 다시 열리지 않던 것** — 1.4.0에 넣은 키 막기(개발 도구 · 인쇄 · 새로 고침 키)가 속이는 웹 페이지가 흔히 쓰는 짜임이라 폰의 보호 기능이 그렇게 본 것으로 보여요. 폰에서는 키 막기를 모두 뺐고, PC는 새로 고침 키(F5 · Ctrl+R)만 막아요.
- **편집 보기가 실시간 렌더링으로** — Notion · Obsidian처럼 커서가 있는 문단만 원문으로 보이고, 나머지는 읽기 화면처럼 그려진 모양(굵게 · 수식 · 표 · 체크박스 · 콜아웃)으로 보여요. 그려진 문단을 누르면 그 자리에 커서가 가고, 체크박스와 노트 링크는 그 자리에서 눌려요. 나란히 보기는 그대로예요. 보기 설정의 '편집 보기에서 글 모양으로 보기'로 끌 수 있어요(켜 두면 줄 번호는 숨어요).
- **안 쓰는 그림 정리** — 노트에서 그림 줄을 지우고 저장한 뒤 그 노트를 나가면, 어느 노트도 쓰지 않는 그 그림을 휴지통으로 옮기고 알려 줘요(지우지 않아요 — 휴지통에서 되살려요). 전에 남은 그림은 파일탐색기 설정 → '안 쓰는 그림' [찾기]로 목록을 보고 옮겨요. 동기화도 어느 노트가 쓰는 그림만 서버에서 받아요(휴지통으로 옮긴 그림이 되돌아오지 않게).
- **폰 화면을 덜 답답하게** — 노트 화면: PDF를 열 수 없는 폰에서는 PDF 줄을 빼고 뒤로 단추를 제목 줄로, 단추는 한 줄([저장] · 보기 바꾸기가 앞, 나머지는 옆으로 밀어서). 실험 목록: 고르는 줄 여섯 줄 → 세 줄(종류 · 프로젝트 · 상태는 [거르기]를 누르면). 할 일: [⚙] · [+ 할 일]을 주 제목 줄로.
- **위쪽 공간을 줄였어요(PC)** — 논문 메모 위 띠가 한 줄이 됐어요: [뒤로] · [메모 채우기] · (오른쪽) PDF 단추들. 파일 경로는 줄에서 빼고, 탭이나 노트 제목 · 📄에 마우스를 올리면 보여요.
- **알림은 5초 뒤 저절로 사라져요** — 지웠어요 · 옮겼어요 같은 알림을 닫지 않아도 돼요. 마우스를 올려 두는 동안은 기다려요([되돌리기]를 누를 수 있게).
- **PDF로 내보낸 뒤 [탐색기에서 보기]** — 저장한 PDF가 있는 폴더를 바로 열어요.
<!-- INMENTE_RELEASE:1.5.0:END -->

<!-- INMENTE_RELEASE:1.4.0:START -->
### inMente 1.4.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.4.0/inMente-Setup-1.4.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.4.0/inMente-1.4.0.apk)

- **노트 탭(PC)** — 연 노트가 위에 탭으로 쌓여요. ✕로 닫고, 끌어서 순서를 바꾸고, Ctrl+Tab으로 넘기고, Ctrl+W로 닫고, Ctrl+Shift+T로 닫은 탭을 되살려요. 저장 안 한 탭에는 ●가 붙고, 닫으려 하면 저장할지 물어요. 탭마다 편집 · 나란히 · 읽기 보기를 따로 기억하고, 다음에 켜면 탭이 그대로 열려요.
- **편집 쪽 서식 단추 줄** — 되돌리기 · 들여쓰기 · 제목 · 굵게 · 인용 · 목록 · 체크 · 코드 · 수식 · 분수 · 표 · 노트 링크 · 그림 · 형광펜 · 글씨색 · 배경색. 수식 단추는 이미 $로 감싼 글을 겹쳐 감싸지 않아요. 표 만들기 창(줄 · 칸 수), 노트 링크 고르기 창, 색 고르기 창(즐겨찾기 · 최근 8색 · 14색 · 직접 입력)도 있어요.
- **글을 고르고 우클릭** — 잘라내기 · 복사 · 붙여넣기 · 모두 선택 · 굵게 · 기울임 · 형광펜 · 수식 상자 · 글씨색 · 배경색.
- **메모에 그림 넣기** — Ctrl+V로 붙여 넣거나 [그림] 단추로 골라요. 그림은 노트 옆 attachments 폴더에 들어가고 폰으로도 동기화돼요.
- **PDF로 내보내기(PC)** — 노트 머리의 [PDF]. 노트 전체 · 고른 곳 · 줄 범위, 글자 크기, 줄 간격, 그림 넣기를 골라 A4 PDF로 저장해요.
- **노트 이름으로 찾기(Ctrl+G)** — 파일탐색기 위 돋보기로도. ↑ · ↓ · Enter로 열어요.
- **텍스트 파일 열기** — .txt · .csv · .json · .yaml · .xml · .html · .css · .js · .py · .log 파일도 파일탐색기에 보이고 노트처럼 고쳐요.
- **읽기 화면을 inLoco와 똑같이** — 각주 · 참조 링크 · 표 칸 정렬 · 바깥 | 없는 표 · 번호 목록 시작 번호 · 문장 속 그림 · __굵게__ · 화살표 등. 틀린 수식은 그 수식만 빨갛게, 열리지 않는 그림 자리에는 알림, 빈 노트에는 '(빈 노트)'.
- **표 정렬 · 열 너비** — widths= 줄이 있는 표는 머리의 ⋮로 오름 · 내림차순 정렬(숫자 · 날짜도), 열 경계를 끌어 너비를 바꿔요.
- **보던 자리 그대로** — 편집 · 나란히 · 읽기를 바꿔도, 다른 노트를 갔다 와도 보던 자리 · 되돌리기 기록 · 고른 곳이 남아요.
- **단축키 · 보기** — Ctrl+\로 나란히 보기 켜고 끄기, 읽기 보기에서 Ctrl+Z / Ctrl+Y로 체크박스 되돌리기. 보기 설정에 배율 밀대 · 숫자 칸과 맞춤법 밑줄 켜고 끄기, Ctrl+휠은 한 칸에 한 단계. 노트 머리의 연필로 바로 이름 바꾸기. F5 · Ctrl+R을 눌러도 화면이 새로 고쳐지지 않아요.
- **고침: Windows 줄 끝(CRLF)으로 저장된 노트** — 한 줄만 고쳐도 파일 전체의 줄 끝이 바뀌고, 되돌려도 '저장 안 함'이 남고, 읽기 화면의 체크박스가 엉뚱한 줄을 고칠 수 있었어요. 이제 줄 끝을 그대로 지켜요.
<!-- INMENTE_RELEASE:1.4.0:END -->

<!-- INMENTE_RELEASE:1.3.2:START -->
### inMente 1.3.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.3.2/inMente-Setup-1.3.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.3.2/inMente-1.3.2.apk)

- **장 제목 없는 짧은 논문도 메모가 채워져요** — Nano Letters 같은 짧은 논문은 본문에 장 제목이 없어서, 본문 전체를 Introduction 하나로만 요약하고 Results · Discussion · Conclusions는 '해당 섹션 없음'이 됐어요. 이제 그런 논문은 본문 전체에서 섹션마다 제 몫만 골라 요약해요(아래에 '장 제목이 없는 본문에서 이 부분을 요약'이라고 적혀요). 맺음 문단이 실험 방법 장 뒤에 있는 논문도 결론에 들어가요.
- **Methods · Experimental 중 한쪽만 있으면 그렇게 알려요** — Methods는 이론 · 계산 방법, Experimental은 실험 방법 칸이에요. 실험 논문의 Methods에 '해당 섹션 없음'이라고만 적혀 빠뜨린 것처럼 보였는데, 이제 '실험 방법은 아래 Experimental에 있어요'처럼 다른 칸을 가리켜요.
- 이미 채운 메모는 **[다시 채우기]**를 한 번 눌러 주세요 — 새 방식으로 처음부터 다시 채워요.
<!-- INMENTE_RELEASE:1.3.2:END -->

<!-- INMENTE_RELEASE:1.3.1:START -->
### inMente 1.3.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.3.1/inMente-Setup-1.3.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.3.1/inMente-1.3.1.apk)

- **이번 주 할 일이 끊기지 않고 따라가요** — 이번 주 할 일에서 날짜를 정한 뒤 할 일 쪽(고치기 창 · 폰 · inLista)에서 그 할 일의 날짜를 바꾸면 '끊김'이 떴어요. 이제 같은 제목의 할 일을 찾아 새 날짜로 다시 이어요. 같은 주면 날짜만 고치고, 다음 주나 다른 주로 옮겼으면 그 주의 할 일로 옮겨요. 엉뚱한 것과 잇지 않게, 옛 날짜 앞뒤 8주 안에 같은 제목이 딱 하나일 때만 따라가요(여럿이거나 없으면 전처럼 '끊김').
<!-- INMENTE_RELEASE:1.3.1:END -->

<!-- INMENTE_RELEASE:1.3.0:START -->
### inMente 1.3.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.3.0/inMente-Setup-1.3.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.3.0/inMente-1.3.0.apk)

- **AI 메모 채우기가 더 정확하게** — 낱말 사이 빈칸을 따로 조판한 PDF(JACS 등)에서 AI가 받는 글의 낱말이 모두 붙어 있던 것을 고쳤어요(모든 메모 채우기에 좋아져요). 문단 첫머리의 굵은 소제목(예: "Principles of the Measurement.")도 알아보고, 따로 Methods 장이 없는 논문이면 방법을 설명하는 소제목 부분을 Methods로 요약해요. 실험 방법이 보충 자료(SI)에만 있다고 적힌 논문은 '해당 섹션 없음' 대신 그렇게 알려 줘요. 예전에 채운 메모는 [다시 채우기]를 누르면 새 방식으로 처음부터 채워요.
- **PDF 읽으며 AI에게 묻기** — PDF에서 글을 골라 [AI에게 묻기]를 누르면 PDF 위쪽에 질문 칸이 열려요. 질문을 적고 [묻기](Ctrl+Enter)를 누르면 고른 글과 그 쪽의 글을 바탕으로 짧게 답해 줘요(수식도 그려져요). 이어서 물으면 앞의 질문도 함께 보내요. 메모가 열려 있으면 답마다 [메모에 넣기]로 질문 · 답을 메모에 넣을 수 있어요. 질문 한 번에 AI를 한 번 불러요(PC · Claude Code 연결 필요).
<!-- INMENTE_RELEASE:1.3.0:END -->

<!-- INMENTE_RELEASE:1.2.1:START -->
### inMente 1.2.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.2.1/inMente-Setup-1.2.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.2.1/inMente-1.2.1.apk)

- **노트를 다른 폴더로 옮기면 그림도 함께** — 1.2.0부터 그림(PDF에서 잘라 낸 그림 · 실험 사진)은 노트 옆 attachments 폴더에 있어서, 노트만 옮기면 메모 속 그림이 깨졌어요. 이제 노트를 옮기면(끌어 옮기기 · 이름 바꾸기 · 여러 개 옮기기) 그 노트가 쓰는 그림을 새 폴더의 attachments로 복사해요. 같은 그림을 쓰는 다른 노트가 있을 수 있어서 옛 그림은 지우지 않아요. 복사하지 못한 그림이 있으면 옮겼다는 알림에 알려요.
<!-- INMENTE_RELEASE:1.2.1:END -->

<!-- INMENTE_RELEASE:1.2.0:START -->
### inMente 1.2.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.2.0/inMente-Setup-1.2.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.2.0/inMente-1.2.0.apk)

- **노트 찾기 · 바꾸기** — 노트에서 Ctrl+F(또는 머리의 돋보기)로 찾기 줄이 떠요. 몇 번째인지(3/12) 보이고, Enter는 다음 · Shift+Enter는 이전이에요. [바꾸기 펼치기]로 하나씩 또는 [전부] 바꿀 수 있고, [전부]는 Ctrl+Z 한 번에 되돌아가요. 찾은 곳은 편집 쪽과 읽기 쪽 모두 노랗게 칠해지고, 읽기 쪽도 그 자리로 굴러가요. 읽기 화면에서는 찾기만 돼요.
- **나란히 보기에서 읽기 쪽 우클릭 → [이 위치로 이동]** — 그 글자 자리로 편집 쪽 커서가 옮겨 가요(inLoco와 같게). [복사] · [모두 선택]도 있어요.
- **PDF에서 Alt+끌기로 아무 곳이나** — 그림 · 표 · 수식 영역을 Alt를 누른 채 끌어 고르고 [메모에 인용]을 누르면, 그 영역 그림이 메모 옆 attachments 폴더에 저장되고 메모에 인용(그림 + 쪽 링크)으로 들어가요. 형광펜이 켜져 있으면 PDF에도 그 영역이 칠해지고, 우클릭으로 지울 수 있어요. Esc로 고른 것을 풀어요.
- **노트 읽기 상태** — 논문 · 자료 메모 위쪽에서 안 읽음 · 읽는 중 · 다 읽음을 고를 수 있어요. 파일 목록 이름 앞에 색 점(읽는 중 파랑 · 다 읽음 초록)이, 타일에는 글로 보여요.
- **그림은 노트 옆 attachments 폴더에 · 폰과도 맞춤** — 실험 사진도 이제 실험 기록 옆 attachments 폴더에 들어가요(전에 넣은 사진은 그대로 보여요). 노트 옆 그림은 폰과도 맞춰져요 — 처음 한 번 서버에 준비를 붙여 넣어야 해요(설정 → 동기화에 안내가 떠요).
<!-- INMENTE_RELEASE:1.2.0:END -->

<!-- INMENTE_RELEASE:1.1.10:START -->
### inMente 1.1.10

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.10/inMente-Setup-1.1.10.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.10/inMente-1.1.10.apk)

- **Workflow에서 나란한 실험이 한눈에** — 가로는 지금처럼 날짜순이고, 한 기록에서 갈라진 실험은 각자 한 줄을 차지해 그 줄을 따라 이어져요(예: 계획 → casting (1) → cycling CB가 위 줄, casting (2) → cycling LP가 아래 줄, 둘이 Phase1에서 모임). 몇 칸 건너 이어지는 화살표는 먼저 제 줄로 내려가서 들어가, 다른 카드 뒤로 숨지 않아요.
- **목표 흐름도 같은 방식** — 일정 → 목표 [크게] → [흐름]에서 단기 목표에 이은 실험들이 위 → 아래 날짜순으로 놓이고, 이전 기록끼리 화살표로 이어지며, 갈라진 실험은 옆 칸으로 나란히 가요. 단기 목표로는 각 갈래의 마지막 실험만 이어져요.
<!-- INMENTE_RELEASE:1.1.10:END -->

<!-- INMENTE_RELEASE:1.1.9:START -->
### inMente 1.1.9

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.9/inMente-Setup-1.1.9.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.9/inMente-1.1.9.apk)

- **갈라졌다 모이는 실험** — 이전 기록을 여러 개 고를 수 있어요. 실험 2 · 3을 나란히 하고 둘 다 실험 4로 이으면 Workflow에서 화살표가 4로 모여요. 기록 위 칸에 '이전 기록' · '다음 기록'이 이름 칩으로 보이고(누르면 열기 · ×로 빼기), [+ 더하기]로 어느 쪽에서든 이을 수 있어요(다음 기록을 고르면 그 기록의 이전 기록에 적혀요). 고리가 생기는 기록은 목록에 나오지 않아요. 이전 기록이 여럿이면 변수 표를 견줄 기록을 골라요.
- **사진 크게 보기** — 사진 칸의 사진을 누르면 화면 전체로 열려요. PC: 휠로 확대 · 끌어서 옮기기 · ← → 다음 사진 · Esc 닫기. 폰: 두 손가락으로 확대 · 옆으로 밀어 다음 사진 · 두 번 톡하면 확대 ↔ 맞춤 · 뒤로 가기로 닫기. 아래에 '사진 N. 설명'이 보여요.
<!-- INMENTE_RELEASE:1.1.9:END -->

<!-- INMENTE_RELEASE:1.1.8:START -->
### inMente 1.1.8

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.8/inMente-Setup-1.1.8.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.8/inMente-1.1.8.apk)

- **실험 기록에 '사진' 칸** — [칸 더하기] → 사진. [사진 더하기]로 고르거나(폰은 카메라로 바로 찍기도) Ctrl+V로 붙여 넣어요. 사진마다 '사진 1 · 사진 2 …' 번호가 저절로 붙고 설명을 적을 수 있어요. 앞뒤로 옮기거나 빼면 번호가 다시 매겨져요. 사진은 할 일 메모 사진과 같은 곳에 저장돼 PC · 폰에서 같이 보여요(빼면 기록에서만 빠지고, 설명을 적은 사진은 한 번 더 물어요).
- **Workflow — 같은 날 이은 기록은 좌우로** — 같은 날짜라도 이전 기록으로 이어 두면 왼쪽 → 오른쪽으로 놓여 화살표가 옆으로 이어져요(전에는 위아래로 쌓여 화살표가 카드를 뚫고 지나갔어요). 잇지 않은 같은 날 기록은 그대로 위아래로 쌓여요.
- **샘플 계산값 고침 · 풀이** — 활:도:바 비율은 세 칸의 합을 100으로 맞춘 몫으로 계산해요(8:1:1이면 활물질 80% — 전에는 8%로 계산됐어요). 전극 질량이 집전체 무게(넓이 × 면적 질량)보다 크지 않으면 음수 대신 '질량 확인'으로 보여요. 로딩 · 이론 용량을 누르면 그 줄 아래에 식과 넣은 숫자가 보여요.
- **샘플 무게 계산** — 배치 물성 아래 '무게 계산'에서 기준(총 고형분 g / 총 슬러리 g) · 양 · 바인더 용액 농도(wt%) · 목표 고형분(%)을 적으면 활물질 · 도전재 · 바인더 용액(그 안의 바인더 + 용매) · 추가 용매 · 합계를 몇 g씩 달지 보여 줘요. 적은 값은 배치에 저장돼요.
- 실험 기록의 이전 기록 옆 [열기] 단추가 앱 모양으로 보여요.
<!-- INMENTE_RELEASE:1.1.8:END -->

<!-- INMENTE_RELEASE:1.1.7:START -->
### inMente 1.1.7

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.7/inMente-Setup-1.1.7.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.7/inMente-1.1.7.apk)

- **[칸 더하기] 메뉴가 잘리지 않아요** — 실험 기록 맨 아래의 [칸 더하기]를 누르면 메뉴가 기록 칸 끝에서 잘려 안 보였어요. 이제 자리가 넓은 쪽(보통 위)으로 펼치고, 자리가 모자라면 메뉴 안에서 스크롤돼요. 다른 고르기 메뉴도 같아요.
- **고치는 칸에서도 화살표가 바로 바뀌어요** — 실험 기록 칸에 `->` `<-` `<->` `=>` `<=>`를 치면 그 자리에서 → ← ↔ ⇒ ⇔ 글자로 바뀌어요. 전에는 `->` `<-`가 글꼴 때문에 화살표처럼 보이기만 했고, `<->`는 깨져 보였어요. 수식(`$…$`)과 코드 안은 그대로 두고, `<=`(작거나 같음)도 그대로예요.
<!-- INMENTE_RELEASE:1.1.7:END -->

<!-- INMENTE_RELEASE:1.1.6:START -->
### inMente 1.1.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.6/inMente-Setup-1.1.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.6/inMente-1.1.6.apk)

- **실험 기록의 '목표' 칸이 늘 보여요** — 프로젝트가 있는 기록이면 정보 줄에 '목표'가 늘 있어요. 그 프로젝트에 아직 단기 목표가 없으면 펼쳤을 때 '일정 → 할 일의 목표 칸에서 먼저 적어요'라고 알려 줘요(전에는 칸이 아예 숨어 있었어요).
- **갈래를 뺐어요** — 실험 기록의 '갈래' 고르기가 없어졌어요. 이전 기록(자동 · 직접 고르기)과 같은 일을 해 헷갈렸어요. 나란히 하는 실험은 '이전 기록'으로 이으면 돼요. Workflow 줄은 프로젝트 × 종류마다예요.
- **목표 창에서 프로젝트 이름이 두 번 나오던 것** — 묶음 위의 큰 프로젝트 이름(처음 마인드맵 모양에서 남은 것)을 뺐어요. 프로젝트가 하나뿐이라 고르는 단추가 없을 때만 보여요.
<!-- INMENTE_RELEASE:1.1.6:END -->

<!-- INMENTE_RELEASE:1.1.5:START -->
### inMente 1.1.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.5/inMente-Setup-1.1.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.5/inMente-1.1.5.apk)

- **실험 기록 칸 — 누르면 고치기 · 수식** — 칸은 평소에 그려진 모양(마크다운 · `$수식$` · `$$수식$$` · 표 · 목록 · 그림)으로 보이고, 누르면 그 칸만 글로 바뀌어 고쳐요. 밖을 누르거나 Esc면 다시 그려진 모양. 고치는 동안 수식이 있으면 아래에 미리 보기가 같이 나와요. 편집 · 읽기 단추는 없어요. 그려진 칸의 체크박스도 눌러져요.
- **목표 보관** — 다 이룬 장기 목표(체크)에 [보관] 단추가 생겨요. 보관하면 묶인 단기와 함께 목표 창에서 빠지고, 목표 노트 맨 아래 '보관'에 날짜와 함께 남아요. 크게 보기 아래 '보관한 목표'에서 언제든 열어 보고 [되살리기]로 꺼내요.
- **실험 → 단기 목표 잇기** — 실험 기록 위 정보 줄의 '목표'에서 그 프로젝트의 단기 목표를 고르면 그 실험이 그 목표로 이어져요(고른 것만 · 목표 글을 고쳐도 끊기지 않아요).
- **목표 흐름 · 캔버스** — 목표 창 위의 [묶음 · 흐름]에서 [흐름]을 누르면 실험 → 단기 목표 → 장기 목표 → 프로젝트 순서도가 늘 지금 상태로 그려져요. [캔버스로 저장]으로 그때 모습을 캔버스 파일로 남기고(카드를 옮기고 고칠 수 있어요 · Obsidian에서도 열려요), 장기 목표를 보관하면 그 장기의 흐름도 저절로 남아요(보관한 목표의 [흐름]).
- **할 일 화면 오른쪽 칸 크기** — 목록과 오른쪽 칸 사이, 이번 주 할 일과 목표 사이의 경계를 끌어 크기를 바꿔요(두 번 누르면 처음 크기). 처음 크기도 목표 칸이 더 크게 바뀌었어요.
<!-- INMENTE_RELEASE:1.1.5:END -->

<!-- INMENTE_RELEASE:1.1.4:START -->
### inMente 1.1.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.4/inMente-Setup-1.1.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.4/inMente-1.1.4.apk)

- **실험 기록 제목** — 기록을 열면 맨 위에 제목이 크게 보이고, 눌러서 고칠 수 있어요(Enter로 저장 · Esc로 취소). 무엇을 적고 있는지 늘 보여요.
- **본문 하나로 시작 · 칸은 골라서** — 새 기록은 '본문' 칸 하나로 시작해요. 아래 [칸 더하기]에서 목적 · 가정 · 모델 · 변수 설정 · 샘플 선택 · 파라미터 · 변인 통제 · 실험 환경 · 주의사항 · 유도 · 수렴 · 이전 실험과의 변동사항 · 결과 · 해석 · 결론을 골라 더하고, 이름을 직접 지은 칸도 더할 수 있어요. 비어 있는 칸은 ×로 빼요. 이미 만든 기록은 그 기록에 있는 칸만 보여요.
- **프리셋** — [틀로 저장]이 [프리셋으로 저장]이 됐어요. 칸을 짠 기록을 프리셋으로 저장해 두면 [기록]의 '시작 내용'에서 골라 그 칸들로 시작해요(본문 · 결과 · 해석 글은 비워서 저장). 종류마다 마지막으로 고른 시작 내용을 기억해요. 예전처럼 칸이 다 있는 '기본 틀'도 고를 수 있어요.
<!-- INMENTE_RELEASE:1.1.4:END -->

<!-- INMENTE_RELEASE:1.1.3:START -->
### inMente 1.1.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.3/inMente-Setup-1.1.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.3/inMente-1.1.3.apk)

- **주간 보고 새 틀에 summary** — [이번 주 보고]로 만드는 새 보고 맨 위에 노션 시절처럼 `**summary**`와 빈 줄 하나가 생겨요(지난 보고의 요약 제목 모양을 따라요 · 요약 글은 비워요).
- **들여쓰기 한 칸으로** — 새 보고의 항목 아래 줄이 Tab을 두 번 누른 것처럼 깊게 들여 써지던 것을 고쳤어요(편집기의 Tab 한 칸 = 띄어쓰기 둘). 지난 보고의 '다음주 목표'에서 옮겨 오는 줄도 같은 단위로 맞추고, 그 안의 깊은 줄은 단계만큼 들여 써요.
<!-- INMENTE_RELEASE:1.1.3:END -->

<!-- INMENTE_RELEASE:1.1.2:START -->
### inMente 1.1.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.2/inMente-Setup-1.1.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.2/inMente-1.1.2.apk)

- **주간 보고 할 일을 미리 넣기** — 매주 '주간 보고 쓰기' 할 일을 그 요일이 되어서가 아니라 그 주가 시작될 때(그 주에 앱을 처음 열 때) 고른 요일 날짜로 미리 넣어요. 이번 주 할 일 목록에서 미리 보여요.
- **이번 주 건너뛰기** — 미리 넣은 뒤에도 주간 보고 페이지 위의 [이번 주 건너뛰기]로 뺄 수 있어요. 넣어 둔 할 일은 휴지통으로 옮겨요(일정 설정의 휴지통에서 되살릴 수 있어요 · 체크한 할 일은 그대로). [되돌리기]를 누르면 다시 넣어요.
- **요일을 바꾸면** — 주간 보고 설정에서 요일을 바꾸면 이번 주에 넣어 둔 할 일도 새 요일로 옮겨요(이미 지난 요일로는 옮기지 않아요).
<!-- INMENTE_RELEASE:1.1.2:END -->

<!-- INMENTE_RELEASE:1.1.1:START -->
### inMente 1.1.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.1/inMente-Setup-1.1.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.1/inMente-1.1.1.apk)

- **단기 목표를 장기 목표에 묶기** — 목표가 장기마다 한 묶음이 됐어요: 위에 그 장기를 이루는 단기 목표 카드들 → 감싸는 표시 → 맨 아래 장기 목표. 장기 카드에는 '단기 1/3'처럼 이룬 수가 보여요.
- **크게 보기에서** — 맨 아래 칸에 장기 목표를 더하고, 묶음마다 '단기 목표' 칸에 적으면 그 장기에 묶여요. 단기의 [묶기]로 다른 장기에 옮기거나 묶지 않을 수 있어요. 장기를 지우면 거기 묶인 단기는 지우지 않고 '아직 장기에 묶지 않은 단기'로 옮겨요.
- **파일** — `schedule/goals/<프로젝트>.md`에서 장기 줄 아래 들여 쓴 줄이 그 장기에 묶인 단기예요. 1.1.0에 적은 목표는 그대로 읽혀요(단기는 '아직 묶지 않은 단기'로).
<!-- INMENTE_RELEASE:1.1.1:END -->

<!-- INMENTE_RELEASE:1.1.0:START -->
### inMente 1.1.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.1.0/inMente-Setup-1.1.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.1.0/inMente-1.1.0.apk)

- **프로젝트별 장기 · 단기 목표** — 일정 → 할 일 화면 오른쪽 아래 '목표' 칸에 실험의 연구 프로젝트마다 장기 · 단기 목표를 마인드맵으로 보여 줘요(가운데 프로젝트 → 장기 · 단기 → 목표). 위의 단추로 프로젝트를 고르고, 칸에서 바로 체크할 수 있어요. 폰은 [이번 주 할 일 · 목표] 창에서요.
- **크게 보기에서 고치기** — 목표 칸의 확대 단추를 누르면 옆 창에 크게 펼쳐져요(넓으면 장기는 왼쪽 · 단기는 오른쪽). 각 가지 아래 칸에 적고 Enter로 더하기 · 글을 눌러 고치기 · [단기로] · [장기로]로 옮기기 · ×로 지우기. 지운 목표는 vault의 '지운 목표' 노트(schedule 폴더)에 남아요.
- **파일** — 목표는 프로젝트마다 vault의 `schedule/goals/<프로젝트>.md` 노트 하나(## 장기 · ## 단기 아래 체크 줄)라 다른 기기와 동기화되고 직접 열어 고쳐도 돼요. 실험 프로젝트 이름을 바꾸면 목표 노트도 함께 따라가요.
<!-- INMENTE_RELEASE:1.1.0:END -->

<!-- INMENTE_RELEASE:1.0.0:START -->
### inMente 1.0.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v1.0.0/inMente-Setup-1.0.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v1.0.0/inMente-1.0.0.apk)

- **inMente 1.0 — 첫 완성판** — 처음에 정한 네 가지(논문 파일탐색기 · 일정과 할 일 · 실험 관리 · 행정 관리)와 PC · 폰 동기화를 모두 갖췄어요. 폰에서 직접 써 보고 확인한 판이에요.
- **바뀐 기능 없음** — 0.11.14와 기능은 같고, 판 번호만 1.0.0으로 올렸어요.
<!-- INMENTE_RELEASE:1.0.0:END -->

<!-- INMENTE_RELEASE:0.11.14:START -->
### inMente 0.11.14

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.14/inMente-Setup-0.11.14.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.14/inMente-0.11.14.apk)

- **논문 그래프(폰) — 글씨 겹침** — 그래프 판이 아래 범례(연구 그룹 이름)를 덮던 것을 고쳤어요. 폰에서는 그래프 화면 전체가 스크롤되고, 판은 화면 높이의 60%, 범례는 그 아래에 끝까지 보여요.
- **파일탐색기 맨 위(PC)** — 설정(톱니)이 단추 아래에 혼자 떨어지던 것을 고쳐, PC도 폰처럼 윗줄 제목 · 설정, 아랫줄 단추예요.
<!-- INMENTE_RELEASE:0.11.14:END -->

<!-- INMENTE_RELEASE:0.11.13:START -->
### inMente 0.11.13

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.13/inMente-Setup-0.11.13.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.13/inMente-0.11.13.apk)

- **실험 Workflow — 보관본 카드가 흐름 안에** — 보관한 기록 묶음은 따로 떨어진 줄이 아니라, 그 기록들이 있던 줄(프로젝트 · 종류)의 묶음 마지막 날짜 자리에 보관본 카드 하나로 압축돼요. '보관본 카드 → 다음 기록 → …'으로 화살표가 이어지고, 카드의 [열기]로 그 보관본을 자세히 볼 수 있어요.
<!-- INMENTE_RELEASE:0.11.13:END -->

<!-- INMENTE_RELEASE:0.11.12:START -->
### inMente 0.11.12

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.12/inMente-Setup-0.11.12.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.12/inMente-0.11.12.apk)

- **실험 Workflow — 보관한 것은 카드 하나로** — 보관한 기록은 Workflow에서 빠지고, 맨 위 '보관본' 줄에 보관본마다 카드 하나(이름 · 기록 수 · 기간)로 보여요. 카드의 [열기]를 누르면 그 보관본이 열려 자세히 볼 수 있어요. 보관한 기록을 이어받은 기록은 그 보관본 카드에서 화살표가 나와요. [보관]은 아직 보관하지 않은 기록만 담아요.
- **파일탐색기 맨 위(폰)** — 윗줄은 '파일탐색기'와 설정(톱니), 아랫줄은 [새 폴더] · [논문 그래프] · [여러 개 고르기]가 글자 잘림 없이 나란히 있어요(폭 360 · 412에서 확인).
- **판 확대 단추** — +, −, 화면에 맞추기를 글자 대신 그림으로 바꿔 원에 꽉 차게 했어요. 폰에서는 판 위쪽에 있어 아래 막대에 가려지지 않아요.
<!-- INMENTE_RELEASE:0.11.12:END -->

<!-- INMENTE_RELEASE:0.11.11:START -->
### inMente 0.11.11

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.11/inMente-Setup-0.11.11.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.11/inMente-0.11.11.apk)

- **실험 프로젝트 이름 바꾸기(폴더까지)** — 실험 → [프로젝트] → ✎에서 새 이름을 넣고 [다음]을 누르면, 무엇이 바뀌는지 먼저 보여요(폴더 · 그 이름을 쓰는 기록 · 샘플 · 메모 · 행정 건 · 보관본). [바꾸기]를 누르면 폴더 이름(experiments/옛 이름 → 새 이름)과 그 파일들을 한꺼번에 바꿔요. 저장 안 한 편집이 있으면 시작하지 않아요. 노트 안에 글로 적은 이름(주간 보고 등)은 그대로예요.
- **행정 — 구매 순서 고침(규칙 2026-08.3)** — 계좌이체의 거래명세서 · 세금계산서는 물건을 받은 뒤(수령 · 정산) 단계로 옮겼어요. 장비 중앙구매(견적 · 수의계약 · 공개입찰)는 산단이 결제하므로 '결제 서류 — 계좌이체'를 띄우지 않아요(세금계산서는 납품 뒤 단계에). 수의계약 증빙 → Tracker 등록 → 견적구매 서류 · 행정선생님께 연락 차례로 바꿨어요.
- 행정 화면에 '새 기본 규칙으로 바꿀까요?'가 뜨면 [바꾸기]를 눌러 주세요. 옛 판은 보관본으로 남고, 진행 중인 건은 시작한 판으로 계속 보여요(새 판으로 볼지 물어요).
<!-- INMENTE_RELEASE:0.11.11:END -->

<!-- INMENTE_RELEASE:0.11.10:START -->
### inMente 0.11.10

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.10/inMente-Setup-0.11.10.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.10/inMente-0.11.10.apk)

- **할 일 — 합칠 사본에서 고르기가 안 되던 것** — 동기화 · 파일 감시로 사본 목록을 다시 읽을 때마다 고른 것이 처음 상태로 되돌아갔어요. 이제 고른 대로 남아요.
- **위젯 [↻] — 앱이 거의 안 보이게** — 누르면 앱이 잠깐 열렸다가 곧바로 홈 화면으로 돌아가고, 동기화는 뒤에서 이어져요(앱을 쓰던 중이면 그대로).
- **파일탐색기 맨 위(폰)** — 제목 아래 한 줄에 [새 폴더] · [논문 그래프] · [여러 개 고르기]가 나란히 있어요.
- **실험 Workflow(폰)** — 판이 아래 막대 밑으로 잘리던 것을 고쳤어요. 화면 전체가 스크롤되고 판은 화면 높이의 70%예요. 긴 설명은 폰에서 숨겼어요.
<!-- INMENTE_RELEASE:0.11.10:END -->

<!-- INMENTE_RELEASE:0.11.9:START -->
### inMente 0.11.9

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.9/inMente-Setup-0.11.9.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.9/inMente-0.11.9.apk)

- **폰에서 구글 캘린더 보기** — 폰의 일정 → [구글 캘린더] 탭에서 PC가 받아 둔 구글 일정을 볼 수 있어요(보기만 · 한 달 전 ~ 석 달 뒤). 폰에는 구글 로그인이 없어서, PC가 일정을 vault의 schedule/google.yaml에 남기면 노트처럼 동기화되어 폰에 와요.
- PC: 설정 → 구글 캘린더 → **폰에서도 보기**(기본 켬). 켠 캘린더만 · 제목 · 시각 · 장소만 남기고, PC 앱이 떠 있는 동안 30분마다(바뀐 것이 있을 때만) 새로 써요. 끄거나 로그아웃하면 그 파일을 휴지통으로 옮겨요. PC가 둘이면 한 PC에서만 켜 두기를 권해요.
- 서버에 SQL을 더 붙여 넣을 필요는 없어요.
<!-- INMENTE_RELEASE:0.11.9:END -->

<!-- INMENTE_RELEASE:0.11.8:START -->
### inMente 0.11.8

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.8/inMente-Setup-0.11.8.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.8/inMente-0.11.8.apk)

- **할 일 — 충돌 알림이 카드에 가려지던 것** — 다른 기기와 같은 때 고쳐 생긴 '살펴보고 합치기' 알림이 할 일 카드 밑에 깔려 안 보였어요(폰). 이제 위 막대 바로 아래에 보여요.
- **폰 — 손가락으로 누르기 쉽게** — 파일 목록 줄 · 찾기 칩 · 판 카드의 [열기] · 샘플 상태 · 쓴 샘플 · 행정 체크 상자 · 아이콘 단추 · 고르기 단추를 손가락 크기로 키웠어요(터치 화면에서만 — PC 마우스는 그대로).
- **폰 — 그 밖** — 알림이 아래 막대를 가리지 않아요 · 쓴 샘플 표의 [빼기]가 옆으로 밀지 않아도 보여요 · 주간 보고 들여쓰기를 줄여 본문이 넓어요 · 노트 편집 │ 읽기 경계를 잡기 쉬워요.
- **폰 — PC 전용 문구 정리** — '파일 이름' 찾기(PDF는 PC에만) · '메모를 열면 PDF도 나란히' 설정 · Ctrl 단축키 안내를 폰에서는 숨겼어요. 행정 건의 서류 폴더는 폰에서 이름만 보여요(여는 것은 PC). 움직임 설정 [Windows 따름]은 [기기 설정 따름]으로.
<!-- INMENTE_RELEASE:0.11.8:END -->

<!-- INMENTE_RELEASE:0.11.7:START -->
### inMente 0.11.7

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.7/inMente-Setup-0.11.7.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.7/inMente-0.11.7.apk)

- **할 일 — 오늘 빈 카드** — 오늘 아직 아무것도 적지 않았어도 오늘 카드가 떠요(이번 주처럼 여러 날을 볼 때도). 카테고리가 하나도 없으면 마지막에 쓴 카테고리 칸이 비어 있어서 +로 바로 적을 수 있어요.
- **폰 — 논문 그래프가 보여요** — 폰에서 [논문 그래프]를 눌러도 아무것도 안 보이던 문제를 고쳤어요.
- **폰 — 판은 보기만** — 논문 묶음 · 실험 보관본 판은 폰에서 보기만 해요(카드 옮기기 · 잇기 · 고치기는 PC). 손가락으로 끌다가 판이 바뀌던 일이 없어요. [새 묶음] · [묶음으로 저장] · 보관본 [기록 남기기] · [이 판으로]도 폰에서는 숨겼어요. 카드의 [열기]는 그대로 돼요.
- **폰 — 화면이 좁아 깨지던 곳** — 실험 기록의 입력 칸이 거의 안 보이던 것(이제 기록 전체가 스크롤 · 입력 칸은 화면 높이만큼) · 노트의 [가 110%] 창이 화면 밖으로 나가던 것 · 아래 막대에서 '파일탐색기' 글자가 넘치던 것 · 주간 보고 제목이 세로로 꺾이던 것 · 샘플 묶음 칸이 옆으로 넘치던 것 · Workflow · 그래프 판이 아래로 잘리던 것을 고쳤어요.
- **폰 — 그 밖** — 실험 보관본에서 뒤로 가기를 누르면 목록으로 돌아와요. 길게 눌러 나오는 '탐색기에서 보기'(폰에서는 안 되는 것)를 뺐어요.
<!-- INMENTE_RELEASE:0.11.7:END -->

<!-- INMENTE_RELEASE:0.11.6:START -->
### inMente 0.11.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.6/inMente-Setup-0.11.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.6/inMente-0.11.6.apk)

- **위젯 [↻] 새로 고침 · 동기화** — 폰 홈 화면 할 일 위젯 오른쪽 위에 [↻]가 생겼어요. 누르면 위젯에 '동기화 중…'이 뜨고, 앱이 잠깐 열려 서버와 맞춘 뒤(설정에서 켜 둔 노트 · 할 일만) 위젯을 새로 그리고 홈 화면으로 돌아가요.
- 앱을 쓰던 중에 [↻]를 누르면 맞추기만 하고 앱은 그대로 둬요. 서버와 맞추기를 꺼 두었으면 위젯만 새로 그려요.
<!-- INMENTE_RELEASE:0.11.6:END -->

<!-- INMENTE_RELEASE:0.11.5:START -->
### inMente 0.11.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.5/inMente-Setup-0.11.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.5/inMente-0.11.5.apk)

- **카드를 누르면 이어진 선만 진하게** — 논문 그래프에서 카드를 누르면 그 카드에 이어진 선이 파랗고 굵어지고, 상관없는 카드와 선은 옅어져요. 빈 곳을 누르면 돌아와요.
- **메모 없는 논문에도 연구 그룹** — 점선 카드 아래에 연구 그룹(교신저자 — 소속)이 보이고, 내 논문과 같은 그룹이면 같은 색 띠가 붙어요. 전에 받아 둔 것은 [인용 관계 가져오기]를 한 번 더 누르면 채워져요.
- **글씨가 잘리지 않게** — 동향 표의 연구 그룹 · 키워드 이름이 '…'로 잘리지 않고 줄을 바꿔 다 보여요. 그래프 카드의 연구 그룹도 두 줄까지 보여요.
- 그룹 범례의 '그 밖'은 '논문이 적은 그룹 · 그룹 모름'이라고 풀어 적었어요.
<!-- INMENTE_RELEASE:0.11.5:END -->

<!-- INMENTE_RELEASE:0.11.4:START -->
### inMente 0.11.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.4/inMente-Setup-0.11.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.4/inMente-0.11.4.apk)

- **실험 Workflow 화살표를 한 가지 모양으로** — 직접 고른 이전 기록의 화살표도 자동으로 이은 화살표와 같은 회색이에요. 보라색 구분을 없앴어요.
- 전에 만든 보관본은 그때 모습 그대로 두어서, 거기 있던 보라색 화살표는 그대로 보여요.
<!-- INMENTE_RELEASE:0.11.4:END -->

<!-- INMENTE_RELEASE:0.11.3:START -->
### inMente 0.11.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.3/inMente-Setup-0.11.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.3/inMente-0.11.3.apk)

- **실험 Workflow — 이름이 닮은 기록끼리 자동으로 이어요** — 예전에는 같은 프로젝트 · 종류에서 바로 앞 날짜의 기록에 이었고, 그날 기록이 여럿이면 파일 이름 차례로 아무거나 골랐어요. 이제는 이름이 닮은 앞 기록(예: 'Coin cell 실험 계획' → 'Coin cell 실험결과 분석')을 먼저 찾아요. 사이에 다른 실험이 끼어 있어도 이름으로 이어요.
- '실험 · 계획 · 결과 · 분석 · 조사 · 측정' 같은 흔한 말, '2차' 같은 숫자, 프로젝트 이름은 견주지 않아요. '을 · 의 · 에' 같은 조사가 붙어도 같은 낱말로 봐요.
- 닮은 이름이 없으면 바로 앞 날짜의 기록에 잇는데, 그날 기록이 여럿이면 어느 것인지 몰라 잇지 않아요(직접 고르면 돼요).
- 직접 고른 이전 기록의 화살표에 붙던 '직접' 글씨를 뺐어요. 보라색 화살표로만 구분해요.
<!-- INMENTE_RELEASE:0.11.3:END -->

<!-- INMENTE_RELEASE:0.11.2:START -->
### inMente 0.11.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.2/inMente-Setup-0.11.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.2/inMente-0.11.2.apk)

- **논문 그래프 글씨가 다 보이게** — 논문 카드를 키워서 제목이 네 줄까지 보여요(영어 제목 130자 남짓). 키워드 카드도 두 줄 제목이 위아래로 잘리지 않아요.
- **선을 부드러운 곡선으로** — 꺾인 선은 한 층에서 나간 선들이 같은 가로줄에 겹쳐서 어느 카드끼리 이어졌는지 안 보였어요. 이제 카드마다 따로 곡선으로 이어져요.
- **읽는 법을 그림 아래에** — '위아래는 연도가 아니라 인용 차례 — 선 위쪽 논문을 아래쪽 논문이 인용'.
- **파일탐색기 맨 위가 잘리지 않게** — 칸이 좁으면 '파일탐색기' 글자가 세로로 꺾이고 단추가 잘렸어요. 이제 제목은 한 줄로 두고, 단추가 넘치면 다음 줄로 내려가요.
<!-- INMENTE_RELEASE:0.11.2:END -->

<!-- INMENTE_RELEASE:0.11.1:START -->
### inMente 0.11.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.1/inMente-Setup-0.11.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.1/inMente-0.11.1.apk)

- **논문 그래프를 나무처럼** — 인용 관계를 층으로 쌓아요. 위에는 인용된 논문(뿌리), 아래에는 그것을 인용한 논문이 오고, 선이 위에서 아래로만 흘러서 덜 엉켜요. 연구 분야도 위에 키워드, 아래에 논문이에요. 선이 하나도 없는 논문은 그림 아래에 연도 차례로 모여요.
- **지금 폴더만** — 파일탐색기에서 고른 폴더(그 아래 폴더까지) 안의 논문만 그래프에 넣어요. 폴더를 안 골랐으면 전체예요. 그래프 맨 위에 '범위: ○○/'로 보여요.
- **'바깥 논문' → '메모 없는 논문'** — 내 논문 여러 편이 함께 인용했지만 아직 메모가 없는 논문이에요. 그 카드의 [메모 만들기]를 누르면 PDF 없이 서지만 든 메모가 지금 폴더에 생기고, 그래프에서 바로 내 논문 카드로 바뀌어요. 나중에 그 PDF로 [서지 가져오기]를 하면 같은 메모에 PDF가 붙어요.
<!-- INMENTE_RELEASE:0.11.1:END -->

<!-- INMENTE_RELEASE:0.11.0:START -->
### inMente 0.11.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.11.0/inMente-Setup-0.11.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.11.0/inMente-0.11.0.apk)

- **논문 그래프** — 파일탐색기 위의 [논문 그래프]를 누르면 [인용 관계 | 연구 분야 | 동향]을 볼 수 있어요.
- **인용 관계** — [인용 관계 가져오기]를 누르면 OpenAlex에서 논문마다 참고문헌을 받아, 내 논문끼리 누가 누구를 인용하는지 화살표(인용한 → 인용된)로 그려요. 내 논문 여러 편이 함께 인용한 바깥 논문도 흐린 점선 카드로 보여요(읽을거리 찾기). 기준은 '2편 이상 · 3편 이상 · 안 보기'에서 골라요. 받은 것은 이 기기에 남아서, 다시 누르면 아직 없는 것만 받아요. 누르기 전에는 인터넷에 묻지 않아요.
- **연구 분야** — 두 편 이상에 붙은 키워드(내가 적은 것 + OpenAlex)를 가운데 두고 그 논문들을 이어요. 논문 카드의 띠 색은 연구 그룹이고, 그룹 이름은 아래에 적혀요.
- **동향** — 연구 그룹 × 연도, 키워드 × 연도 표예요. 칸이 진할수록 그 해 논문이 많아요.
- 논문 카드의 [열기]로 그 메모가 열리고, [← 그래프]로 돌아와요. [묶음으로 저장]을 누르면 지금 그림이 논문 묶음(collections)으로 남아서 카드를 옮기고 고칠 수 있어요(Obsidian에서도 열려요).
<!-- INMENTE_RELEASE:0.11.0:END -->

<!-- INMENTE_RELEASE:0.10.6:START -->
### inMente 0.10.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.6/inMente-Setup-0.10.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.6/inMente-0.10.6.apk)

- **폰 홈 화면 위젯** — 홈 화면을 길게 누르고 위젯에서 'inMente 오늘'을 놓으면, 오늘 할 일이 보여요. 할 일을 누르면 체크되고, 다시 누르면 풀려요. 할 일 목록 파일에 바로 적혀서, 앱을 열거나 동기화하면 다른 기기에도 가요.
- 위젯 위의 [할 일 | 일정]을 누르면 오늘 일정(내 일정)으로 바뀌어요. 시각 · 장소 · 여러 날 일정의 기간이 보여요. 날짜를 누르면 앱이 열려요.
- 카테고리 색 · 남은 할 일 수 · 끝낸 것은 아래로 · 어두운 화면에서는 어두운 위젯. 자정이 지나면 위젯이 내일 것을 보여 줘요(앱이 오늘 · 내일 것을 미리 넘겨 둬요).
- 위젯 정보는 앱을 열 때 · 할 일이나 일정을 고칠 때 · 30분마다 새로 넘겨요. 처음에는 앱을 한 번 열어 주세요. 날마다 같은 할 일이 있어도 그 날 것만 체크해요.
<!-- INMENTE_RELEASE:0.10.6:END -->

<!-- INMENTE_RELEASE:0.10.5:START -->
### inMente 0.10.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.5/inMente-Setup-0.10.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.5/inMente-0.10.5.apk)

- **노트 충돌 사본 고르기** — 두 기기에서 같은 노트를 고쳐 conflicts 폴더에 사본이 생기면, 파일탐색기 위와 설정 → 동기화에 [고르기]가 떠요. 사본을 열면 지금 글과 사본 글을 줄마다 견줘 보여요(지금 글에만 있는 줄은 빨강, 사본에만 있는 줄은 초록).
- 사본마다 셋 중 하나를 골라요: 이 기기 글 그대로(사본은 휴지통으로) · 사본 글로 바꾸기(바꾸기 전 글은 휴지통에 남아요) · 둘 다 노트로(사본을 원래 노트 옆으로 꺼내요). 여러 개를 골라 한 번에 할 수도 있어요. 휴지통으로 간 것은 설정의 휴지통에서 되살려요.
- 할 일 충돌 사본은 전처럼 일정 → 할 일 위의 [살펴보고 합치기]에서 항목별로 골라 합쳐요.
- **폰의 실험 화면** — 좁은 화면에서 '실험' 제목과 [목록 | Workflow]가 글자 하나씩 꺾여 보이던 것을 고쳤어요. [목록 | Workflow]와 종류 고르기는 한 줄을 다 쓰게 했어요.
<!-- INMENTE_RELEASE:0.10.5:END -->

<!-- INMENTE_RELEASE:0.10.4:START -->
### inMente 0.10.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.4/inMente-Setup-0.10.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.4/inMente-0.10.4.apk)

- **병렬 실험 · 갈래** — 같은 날의 실험 기록은 병렬 실험으로 보고 서로 잇지 않아요. 자동 화살표는 같은 프로젝트 · 종류 · 갈래의 앞 날짜 기록에서만 와요.
- 실험 기록 위쪽에 [갈래]가 생겼어요. 기본 갈래 · 이 프로젝트에서 쓴 갈래 · [+ 새 갈래]에서 골라요. Workflow에는 갈래마다 줄이 따로 생겨요(예: 'IEM · 실험 · 갈래 고온').
- [이전 기록]에 '없음 — 여기서 새로 시작'이 생겼어요. 고르면 그 기록은 앞 기록과 잇지 않아요. 직접 고른 이전 기록은 보라색 '직접' 화살표로 이어져요.
- **화살표 모양** — 화살표를 꺾인 선에 둥근 모서리로 바꿔, 머리가 몸통 방향 그대로 카드에 들어가요. Workflow처럼 보기만 하는 판에서는 카드의 파란 잇는 점이 보이지 않아요.
- **프로젝트 이름 바꾸기** — 실험 → [프로젝트] 창에서 프로젝트마다 ✎(이름 바꾸기) · 🎨(색 바꾸기) · 휴지통(빼기)을 눌러요. 바꾸는 것은 보이는 이름이고, 짧은 이름(예: IEM)은 기록 · 샘플 · 폴더가 쓰므로 그대로예요.
- **파일탐색기 여러 개 고르기** — 왼쪽 목록에서 Ctrl(⌘)를 누른 채 누르면 하나씩, Shift를 누른 채 누르면 사이의 것을 모두 골라요. 위의 [여러 개 고르기]를 켜면 누르기만으로 골라요(폰에서도). 고른 것은 위 띠에서 [다른 폴더로] · [휴지통으로](한 번 더 물어요) 한 번에 해요. 고른 것 하나를 끌어 놓으면 고른 것이 모두 옮겨져요. Esc로 모두 풀어요.
<!-- INMENTE_RELEASE:0.10.4:END -->

<!-- INMENTE_RELEASE:0.10.3:START -->
### inMente 0.10.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.3/inMente-Setup-0.10.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.3/inMente-0.10.3.apk)

- **실험 Workflow** — 실험 페이지 위의 [목록 | Workflow]에서 Workflow를 고르면, 거른 기록들이 판 위에 카드로 놓여요. 프로젝트 × 종류마다 한 줄이고, 날짜순으로 왼쪽에서 오른쪽으로 놓여요. 같은 날 기록은 아래로 쌓여요. 고른 보기는 기억해요.
- 화살표는 이전 기록에서 와요. 회색은 같은 프로젝트 · 같은 종류의 바로 앞 기록이고, 보라 '직접'은 기록에서 직접 고른 이전 기록이에요. 카드의 띠는 프로젝트 색이에요. 카드의 [열기]나 두 번 누르기로 그 기록이 열려요. 거르기(종류 · 프로젝트 · 상태 · 찾기)와 기간(최근 1달 · 3달 · 6달 · 1년)도 판에 그대로 걸려요.
- **보관** — Workflow의 [보관]을 누르면 지금 보이는 판이 그때 모습 그대로 보관본이 돼요. 카드마다 그때의 제목 · 날짜 · 종류 · 상태 · 결과가 글로 적혀서, 나중에 원래 기록을 고치거나 지워도 보관본은 그대로예요. 카드의 [열기]는 지금의 원래 기록으로 가요.
- **보관본 고치기 · 기록 쌓기** — 보관본은 열어서 카드를 고치고 옮기고 이을 수 있어요(원래 기록은 그대로). [기록 남기기]를 누르면 지금 모습이 메모와 함께 한 판 쌓이고, 고친 채로 닫으면 저절로 한 판 쌓여요. [기록]에서 예전 판을 보거나 그 판으로 되돌려요. 되돌리기 전 모습도 한 판으로 남아서 아무것도 사라지지 않아요.
- 보관본은 Workflow의 [보관본 N개]에서 열어요. 보관본 화면 맨 위의 휴지통 단추로 지우면 쌓인 판들도 함께 휴지통으로 가요(실험 설정의 휴지통에서 되살려요).
<!-- INMENTE_RELEASE:0.10.3:END -->

<!-- INMENTE_RELEASE:0.10.2:START -->
### inMente 0.10.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.2/inMente-Setup-0.10.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.2/inMente-0.10.2.apk)

- **할 일 시각을 시계로** — 할 일 · 일정 고치기의 시각 칸 옆 🕒를 누르면 시계가 떠요. 오전/오후를 고르고, 시를 누르면 분으로 넘어가요. 분을 누르고 [확인]을 눌러요. 시계에서도 화살표 키 · Enter · Esc가 돼요.
- 시각은 칸에 바로 적어도 돼요: 15:30 · 1530 · 930 · 오후 3:30 · 3시 반 · 3pm. 칸에서 ↑ · ↓는 5분씩(Shift를 같이 누르면 1시간씩) 바꿔요.
- **보충 자료(SI) 메모** — 논문의 SI · supplement PDF는 원래 논문과 DOI가 같아 같은 논문의 사본으로 보였어요. 이제 그 PDF의 서지 칸에 [보충 자료(SI)로 따로 메모]가 있어요. 파일 이름이 SI처럼 보이면 미리 알려 줘요. 보충 자료 메모는 원래 논문 메모 옆에 '_SI'로 생기고 원래 논문과 이어져요. 원래 논문 메모는 그대로예요.
- **논문 카드에 연도** — 묶음 판의 논문 카드 제목 앞에 연도가 보여요(예: 2020 · Creep-Enabled …). 보충 자료 메모 카드는 청록 '보충 자료' 이름표예요.
- **카드 고치기 창 모양** — 내 카드 · 카드에 보일 글 창을 할 일 고치기 창과 같은 모양으로 바꿨어요(여백 · 둥근 입력 칸 · 아래 단추).
<!-- INMENTE_RELEASE:0.10.2:END -->

<!-- INMENTE_RELEASE:0.10.1:START -->
### inMente 0.10.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.1/inMente-Setup-0.10.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.1/inMente-0.10.1.apk)

- **묶음 카드를 끌어 옮겨요** — 이미 놓은 메모 카드도 끌어 옮겨요. 카드를 한 번 누르면 골라지고, 모서리를 끌어 크기를 바꿔요. 노트는 카드의 [열기]나 카드를 두 번 눌러 열어요.
- **카드 종류를 색으로 가려요** — 왼쪽 띠와 이름표: 논문 메모는 파랑 · 자료 메모는 초록 · 노트는 보라 · 내 카드는 주황. 카드 여백을 줄이고 긴 제목은 세 줄까지 보여요.
- **내 카드 틀** — 판의 빈 곳을 두 번 누르면 제목 · 개요 · 본문 칸이 열려요. 카드에는 제목과 개요가 보이고, [본문]을 누르면 본문을 봐요. 아무것도 안 적고 닫으면 빈 카드는 남지 않아요. 본문 보기에서 [카드 지우기]도 돼요.
- **메모 카드에 보일 글** — 메모 카드의 ✎를 누르면 카드에 보일 글을 적어요. 이 글은 그 메모 맨 위 정보의 card 칸에 저장돼서, 메모에서 직접 고쳐도 되고 그 메모를 놓은 묶음마다 같은 글이 보여요.
- **화살표가 잘 보여요** — 화살표를 굵게, 끝을 크게 했어요. 잇는 점과 크기 모서리도 키웠어요. 판 왼쪽 아래의 확대 단추(+ · − · 전체 보기)가 빈 네모로 보이던 것을 고쳤어요.
- **뒤로 가기** — 묶음에서 연 노트는 [← 묶음]을 누르면 그 묶음 판으로 돌아가요. PDF가 있는 메모는 뒤로 단추가 PDF 띠 맨 왼쪽에 있어서, PDF를 나란히 열어도 바로 보여요.
<!-- INMENTE_RELEASE:0.10.1:END -->

<!-- INMENTE_RELEASE:0.10.0:START -->
### inMente 0.10.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.10.0/inMente-Setup-0.10.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.10.0/inMente-0.10.0.apk)

- **논문 묶음** — 파일탐색기 위의 [새 묶음]으로 소주제마다 판을 만들어요(collections 폴더에 저장 · 나무와 타일에 🗂️로 보여요). 왼쪽 나무의 노트를 판으로 끌어 놓으면 카드가 되고, 논문 메모면 제목 · 종류 · DOI가 보여요. 카드를 누르면 그 노트가 열려요.
- 판에서: 빈 곳을 두 번 눌러 글 카드 · 카드를 두 번 눌러 글 고치기 · 카드 가장자리의 점을 끌어 다른 카드와 화살표로 잇기 · 끌어 옮기기 · 고른 카드는 모서리로 크기 바꾸기 · Delete로 카드 · 화살표 지우기. 묶음은 묶음 화면 맨 위의 휴지통 단추로 지워요(휴지통에서 되살림).
- 묶음 파일은 Obsidian의 캔버스와 같은 형식이라 Obsidian에서도 열려요. Obsidian에서 넣은 색 · 묶음 · 그 밖의 칸은 그대로 지켜요.
- **행정 절차 [그림으로]** — 구매 · 출장 건의 '절차' 위에 [목록] · [그림으로]가 생겼어요. [그림으로]는 묶음마다 한 줄로 단계 카드와 순서 화살표를 보여요: 끝낸 단계 초록 · 지금 할 단계 파랑 · 조심할 단계 빨강 · 이 건에 해당 없는 단계는 흐리게 · 질문에 답하면 정해질 단계는 점선. 보기만 하는 그림이고, 체크는 [목록]에서 해요.
<!-- INMENTE_RELEASE:0.10.0:END -->

<!-- INMENTE_RELEASE:0.9.3:START -->
### inMente 0.9.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.9.3/inMente-Setup-0.9.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.9.3/inMente-0.9.3.apk)

- **정렬** — 실험 기록 · 샘플 배치 · 행정 건 · 주간 보고 목록에 [정렬]이 생겼어요: 날짜 · 최근 먼저 / 날짜 · 오래된 먼저 / 이름 · 가나다 / 이름 · 역순. 고른 것은 목록마다 이 기기에 기억해요.
- **주간 보고 지우기** — 보고 · 메모를 펴면 [고치기] 옆에 휴지통 단추가 있어요(고치는 화면에도). 한 번 더 묻고 휴지통으로 옮겨요 — 주간 보고 설정의 휴지통에서 되살려요.
- **지우기가 없던 곳에 지우기** — 실험의 프로젝트(프로젝트 관리 창 · 쓰는 기록 수를 먼저 알려 줘요 · 기록은 그대로), 저장한 틀(새 기록의 시작 내용에서 고르면 [틀 지우기]), 샘플의 칸([필드 추가] 아래 '칸 빼기' — 적어 둔 값은 '기타'로 남고, 계산값이 쓰는 칸은 뺄 수 없어요).
- 주간 보고: 펼친 보고의 글머리표(•)가 보여요. 보고 제목(날짜 · 기간)을 더 크게, 달 · 날짜 표시와 펼친 칸을 둥글게 했어요.
- 주간 보고에서 [고치기]로 연 화면의 단추(글자 크기 · 편집 · 나란히 · 읽기 · 저장)도 파일탐색기와 같은 둥근 모양이에요.
<!-- INMENTE_RELEASE:0.9.3:END -->

<!-- INMENTE_RELEASE:0.9.2:START -->
### inMente 0.9.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.9.2/inMente-Setup-0.9.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.9.2/inMente-0.9.2.apk)

- **vault 목록** — 설정 → vault의 '최근 vault'(5개) 대신 이 기기에서 쓴 vault가 모두 보여요. 누르면 그 vault로 바꾸고, [목록에서 빼기]를 누르면 앱이 그 폴더를 vault로 알아보지 않아요(폴더와 파일은 그대로).
- **새 vault로 무엇을 가져올지 골라요** — 새 폴더를 vault로 만들면, 앞에서 쓰던 vault에서 전부 · 골라서(파일탐색기 노트 · 내 일정 · 실험 · 주간 보고 · 행정) · 가져오지 않기(빈 vault) 중에 골라요. 복사만 하고 원래 vault는 그대로예요. 새 vault에 같은 이름이 있으면 덮지 않아요.
- **vault마다 서버 자리** — 동기화할 때 vault마다 서버에 따로 자리를 써서 다른 vault의 글과 섞이지 않아요(전에는 새 vault를 열면 앞 vault의 글이 서버에서 모두 내려왔어요). 지금 쓰던 vault는 원래 자리를 그대로 써요. PC에서 새로 만든 vault는 새 자리를 저절로 받아요.
- 설정 → 동기화 → '이 vault의 서버 자리'에서 자리를 보고 바꿔요. 폰이나 예전 vault는 여기서 '서버의 자리 보기 → 이 자리와 맞추기'로 PC의 그 vault와 맞춰요.
- 할 일 목록은 어느 vault든 같아요(할 일 서버는 계정에 하나).
<!-- INMENTE_RELEASE:0.9.2:END -->

<!-- INMENTE_RELEASE:0.9.1:START -->
### inMente 0.9.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.9.1/inMente-Setup-0.9.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.9.1/inMente-0.9.1.apk)

- **파일탐색기에는 파일탐색기의 것만** — 다른 페이지가 쓰는 폴더(행정 admin · 일정 inLista · schedule · 실험 experiments · samples · templates · 주간 보고 weeklyupdate)는 파일탐색기 목록에 보이지 않아요. 그 페이지에서 봐요.
- 논문 메모 · 자료 메모 폴더와 직접 만든 노트 · 폴더는 그대로 보여요. 숨긴 폴더의 파일도 그대로 있고, 노트 안의 링크 · 그림은 그대로 열려요.
- **\ 뒤의 기호는 글자 그대로** — \*별표\* → *별표*, \$ → $, \~ → ~ (inLoco 5.6.3과 같게). \alpha처럼 글자 앞의 \와 코드 · 수식 안의 \는 그대로예요.
- **물결 하나 취소선** — ~이렇게~ 써도 취소선이에요(10~20처럼 짝이 없거나 빈칸으로 떨어지면 글자 그대로).
- 문법 도움말에 '기호 그대로'와 물결 하나 취소선을 더했어요.
<!-- INMENTE_RELEASE:0.9.1:END -->

<!-- INMENTE_RELEASE:0.9.0:START -->
### inMente 0.9.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.9.0/inMente-Setup-0.9.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.9.0/inMente-0.9.0.apk)

- **출장 건** — 행정에 [+ 출장 건]이 생겼어요. 국내 · 국외, 학회 참석, 출장 전에 카드로 먼저 결제할 것(학회 등록 · 항공 · 숙소), 날짜에 답하면 해야 할 단계와 서류가 순서도로 나와요.
- 청구 방식(출장 전 청구 · 다녀와서 한 번에)이 저절로 정해지고, 먼저 결제했으면 '다음 달 15일 지출 처리' 마감이 보여요.
- 학회 등록 · 항공(여정안내서) · 숙소(1박 기준 · USD 결제) · 환율 증빙(신청일 · 출장 첫날) · 학회 뱃지 사진 · 귀국 보고(귀국보고서 · 출입국사실증명원 · 명찰) · 식대 빼기 · 자가용 유류비까지 가이드 순서대로 나와요. 단계마다 가이드의 그 절을 바로 열어 볼 수 있어요.
- **출장 서류 폴더** — 행정 설정에서 결제 서류 폴더와 따로 골라요(예: Purchasing\출장). 출장 건에서 [폴더 만들기]를 누르면 '출장_연.월.일_이름' 폴더와 그 안에 학회 등록 · 교통(국외는 항공) · 숙소 폴더를 같이 만들어요. 넣은 파일로 서류 체크를 제안해요.
- 행정 목록에서 출장 건은 하늘색 칸(국내 출장 · 국외 출장)으로 보여요.
- 행정 묶음을 마쳐서 가운데 번호를 올렸어요(0.8 → 0.9).
<!-- INMENTE_RELEASE:0.9.0:END -->

<!-- INMENTE_RELEASE:0.8.8:START -->
### inMente 0.8.8

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.8/inMente-Setup-0.8.8.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.8/inMente-0.8.8.apk)

- **새 페이지 [주간 보고]** — 왼쪽 메뉴에 생겼어요. 노션처럼 연도 → 달 → 주를 눌러 접었다 펴고, 주를 펴면 그 자리에 내용이 보여요. [고치기]로 바로 고쳐요.
- **노션 파일을 주마다 나누기** — 주간 보고 폴더(weeklyupdate)에 노션에서 내보낸 파일이 있으면 [주마다 나누기]가 떠요. 한 번 묻고, 원래 파일은 그대로 둔 채 주마다 파일 하나(weeklyupdate/연도/연.월/)로 복사해요. 그림도 그대로 보여요.
- **[이번 주 보고]** — 이번 주 금요일 이름(예: 261002 (260925~261001))으로 새 보고를 만들어 열어요. 지난 보고의 큰 항목을 틀로 쓰고, 지난주 '다음주 목표'는 이번 주 '이번주 목표'로 옮겨 와요. 이미 있으면 그것을 열어요.
- **[+ 메모]** — 회의 메모 · 발표 피드백을 날짜와 이름으로 그 달에 만들어요.
- **매주 '주간 보고 쓰기' 할 일** — 주간 보고 설정(⚙)에서 켜면 매주 고른 요일(기본 목요일)에 할 일 목록에 하나 넣어요. 이름과 분류도 고를 수 있어요. 이번 주만 빼려면 주간 보고 페이지 위의 [이번 주 건너뛰기]를 눌러요. PC와 폰이 한 주에 한 번만 넣어요.
- 주간 보고 설정에 휴지통도 있어요(지운 주간 보고 · 회의 메모).
<!-- INMENTE_RELEASE:0.8.8:END -->

<!-- INMENTE_RELEASE:0.8.7:START -->
### inMente 0.8.7

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.7/inMente-Setup-0.8.7.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.7/inMente-0.8.7.apk)

- **노트에 문법 도움말** — 파일탐색기에서 노트를 열면 위쪽에 ? 버튼이 있어요. 누르면 옆에 [단축키 · 문법] 창이 열려요(inLoco처럼).
- 제목 · 강조 · 색 · 목록 · 체크박스 · 접었다 펴는 제목 · 표와 칸 너비 · 수식 · 코드 · 링크 · PDF 쪽 링크 · 그림 크기 · 알림 칸 · 숨김 메모 · 단축키를 찾아볼 수 있어요. 예: 'toggle', '표 너비'.
- 항목마다 예제 글과 **읽기 화면에 보이는 모양**을 함께 보여 줘요. 복사 버튼으로 예제를 복사해 노트에 붙여 넣으면 돼요.
<!-- INMENTE_RELEASE:0.8.7:END -->

<!-- INMENTE_RELEASE:0.8.6:START -->
### inMente 0.8.6

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.6/inMente-Setup-0.8.6.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.6/inMente-0.8.6.apk)

- **새 앱 아이콘** — 비커 안에 이름을 넣은 새 로고로 바꿔서 아이콘이 꽉 차 보여요(전에는 그림 아래 이름까지 넣어 작아 보였어요). 설정 → 앱 정보의 로고도 새로 다듬은 모양이에요.
- **행정 · 실험에도 ⚙ 설정 버튼** — 행정은 '행정' 제목 옆, 실험은 [기록 · 샘플] 전환 오른쪽에 있어요. 누르면 그 페이지의 설정(행정: 결제 서류 폴더 · 휴지통 / 실험: 휴지통)으로 가요.
- **결제 서류 폴더를 그림으로** — 행정 설정과 서류 폴더 칸에 ① 결제 서류 폴더(모든 건 폴더가 들어 있는 위 폴더, 예: 결제) → ② 그 바로 아래 폴더(예: 0. 견적 요청 · 0. 카드결제) → ③ 건 폴더가 그려져요. 고른 폴더가 있으면 그 이름으로 그려요.
- 건 폴더 하나를 결제 서류 폴더로 잘못 고르면 알려요 — 고른 폴더 안에 폴더가 없을 때, 그리고 결제 서류 폴더 자체를 건 폴더로 연결하려 할 때.
- **분류 폴더 안의 건 폴더도 연결** — 결제 서류 폴더 안이면 몇 단계 아래든(5단계까지) 이어요(예: 결제\0. 견적 요청\MTI Korea_2026.07.27_Blade saw).
- **[폴더 만들기]에서 만들 자리를 골라요** — 결제 서류 폴더 바로 아래의 폴더가 '어디에 만들까요'에 나와요. 과제 이름이 든 폴더, 아니면 결제 방식(카드 → 카드결제 · 계좌이체 → 견적 요청)으로 먼저 골라 두고, 바꿀 수 있어요.
- 새 폴더 이름의 날짜를 실제로 쓰는 모양(2026.07.27)으로 지어요.
- 연결한 폴더를 다른 분류 폴더로 옮겨도, 결제 서류 폴더 안에서 같은 이름을 찾아 다시 이어요(같은 이름이 둘 이상이면 고르지 않고 알려요).
- **큰 가이드 그림도** — 그림 하나의 상한을 10MB에서 20MB로 올렸어요. 출장 가이드의 학회 뱃지 사진(17MB)이 빠졌던 까닭이에요. 같은 가이드를 다시 가져오면 빠진 그림만 채워져요.
<!-- INMENTE_RELEASE:0.8.6:END -->

<!-- INMENTE_RELEASE:0.8.4:START -->
### inMente 0.8.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.4/inMente-Setup-0.8.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.4/inMente-0.8.4.apk)

- **구매 방식이 저절로** — 재원 · 단가 · 총액을 넣으면 산단 중앙구매 기준표(가이드 3.2의 표 · 부가세 별도)대로 재량구매 · 견적구매 · 공개입찰 · 수의계약이 정해져요(민간 · 교내 과제 예외 포함). 총액이 2천만 원을 넘으면 수의계약 사유가 있는지만 물어요. 질문 칸 아래에 '구매 방식'이 보여요.
- **새 기본 규칙으로 바꾸기** — 행정 화면에 '새 기본 규칙이 있어요'가 뜨면 [새 기본 규칙으로 바꾸기]를 눌러요. 지금 규칙은 보관본으로 남고, 진행 중인 건은 그 판으로 계속 보이다가 건마다 바꿀지 물어요.
- **결제 서류 폴더** — 행정 설정(⚙)에서 드롭박스에 올리기 전의 로컬 폴더를 한 번 골라요. 구매 건 화면에서 [폴더 만들기]를 누르면 가이드 방식 이름(업체이름_연.월.일_구매품요약 · 장비는 _장비 안)으로 폴더가 생기고, 들어간 파일 목록과 [폴더 열기]가 보여요. 파일 이름을 보고 '폴더에 있는 것 같아요: 견적서.pdf [체크]'로 서류 체크를 제안해요(체크는 직접). 파일은 읽기만 해요.
- **가이드 그림도 같이** — [가이드 가져오기]가 원문이 가리키는 그림(attachments 등)도 같이 가져와요. 전에 그림 없이 가져온 가이드는 같은 파일을 다시 가져오면 그림만 채워져요. (그림은 아직 폰으로 동기화되지 않아 PC에서만 보여요.)
- 순서도의 묶음 제목(규정 확인 · 사전 작업 · 구매 · 수령 · 정산)을 번호와 띠로 크게 보여요.
<!-- INMENTE_RELEASE:0.8.4:END -->

<!-- INMENTE_RELEASE:0.8.3:START -->
### inMente 0.8.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.3/inMente-Setup-0.8.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.3/inMente-0.8.3.apk)

- **행정 → 구매 건** — [+ 구매 건]을 만들고 과제 · 재원 유형 · 비목 · 금액 · 결제 방식 · 해외 구매에 답하면, 거쳐야 할 단계가 세로 순서도로 나와요(규정 확인 → 사전 작업 → 구매 → 수령 · 정산). 지금 할 단계가 강조되고, 단계마다 판단(예: 재량구매 가능) · 챙길 서류(체크) · 마감(예: 카드 결제 → 다음 달 15일 지출결의) · 가이드의 해당 절이 있어요.
- 모든 건 화면 위에 '처음 해 보는 절차는 가이드를 먼저 읽고, 실행 전에 꼭 경험자와 확인'을 둬요. 앱은 행정 판단을 대신하지 않아요.
- **규칙은 파일로** — 구매 가이드를 옮긴 규칙이 vault의 admin/rules/purchasing.yaml에 생겨요. 규정이 바뀌면 이 파일만 고치면 돼요. 진행 중인 건은 시작할 때의 규칙 판으로 계속 보이고, 새 판이 있으면 달라지는 것을 보여 준 뒤 바꿀지 물어요.
- **[가이드 가져오기](PC)** — 가이드 원문 md를 골라 vault의 admin/guides로 가져와요(같은 이름은 덮지 않아요). 원문은 앱에 넣지 않았어요. 단계의 [가이드 …]를 누르면 그 절만 보여요.
- **휴지통은 페이지별 설정에** — 파일탐색기 · 일정 · 실험 · 행정의 설정(⚙)에 그 페이지에서 지운 것만 보여요. 전체 설정의 휴지통은 뺐어요.
<!-- INMENTE_RELEASE:0.8.3:END -->

<!-- INMENTE_RELEASE:0.8.2:START -->
### inMente 0.8.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.2/inMente-Setup-0.8.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.2/inMente-0.8.2.apk)

- **휴지통 화면** — 설정 → 휴지통에서 지운 노트 · 실험 기록 · 샘플 배치를 지운 시각마다 모아 보여요. [되살리기]를 누르면 원래 자리로 돌아가요. 그 자리에 같은 이름이 있으면 덮지 않고 이름 뒤에 '-되살림'을 붙여요. 한 번에 지운 것은 [모두 되살리기]로.
- 앱은 휴지통을 비우지 않아요(파일을 잃지 않게). 비우려면 Windows 탐색기에서 vault 안의 .trash 폴더를 지워요.
- 지울 때 뜨는 안내도 '설정 → 휴지통에서 되살릴 수 있어요'로 바꿨어요.
<!-- INMENTE_RELEASE:0.8.2:END -->

<!-- INMENTE_RELEASE:0.8.1:START -->
### inMente 0.8.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.1/inMente-Setup-0.8.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.1/inMente-0.8.1.apk)

- **사용 완료가 저절로** — 실험 기록의 '쓴 샘플'에 적힌 전극은 샘플 표의 상태가 '사용 완료'로 보여요. 기록에서 빼면 다시 '보관'이에요. 상태를 누르면 폐기 ↔ 되돌리기만 해요. 배치 목록에도 사용 완료 수가 보여요.
- 전극 표 아래에 안내를 넣었어요 — '사용' 칸은 실험 기록 화면의 '쓴 샘플'에서 그 전극을 고르면 저절로 채워지고, 거기서 빼면 사라져요.
- **실험 기록 · 배치 지우기** — 정보 줄 끝의 휴지통 단추로 지워요. 한 번 더 묻고, 지우면 달라지는 것(그 배치를 쓴 기록 수 · 풀리는 사용 완료)을 알려 줘요. 파일은 없애지 않고 휴지통(.trash)으로 옮겨서 되살릴 수 있어요.
<!-- INMENTE_RELEASE:0.8.1:END -->

<!-- INMENTE_RELEASE:0.8.0:START -->
### inMente 0.8.0

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.8.0/inMente-Setup-0.8.0.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.8.0/inMente-0.8.0.apk)

- **샘플 관리** — 실험 페이지 위의 [기록 · 샘플]에서 샘플로 가요. 슬러리 한 번이 배치 하나, 거기서 찍은 전극들이 그 안의 한 장들이에요. 배치마다 활물질 · 활:도:바 비율 · 집전체 · 비용량을 적고, 전극마다 넓이 · 두께 · 질량 · 측정 용량을 표에 적어요.
- **로딩 · 이론 용량을 계산해서** 표에 보여 줘요(파일에는 적은 값만 남아요). 전극은 [보관 · 폐기]로 표시하고, [전극 더하기]로 늘려요.
- **[필드 추가]** — 필요한 칸(예: 기공률)을 언제든 더해요. 전극마다 칸인지 배치에 하나인지, 수인지 글인지 골라요. 정의에 없는 값도 지우지 않고 '기타'로 보여요.
- **실험 기록 ↔ 샘플** — 기록 화면의 '쓴 샘플'에서 전극을 골라요. 고른 전극의 값과 계산값이 기록 화면에 함께 보이고, 샘플 쪽 표에는 그 전극을 쓴 기록이 '사용'으로 나와요. 누르면 서로 오가요.
- 실험 기록의 상태 · 종류 · 날짜를 바꾸면 **바로** 바뀌어요(전에는 0.5초쯤 늦었어요). 상태마다 색이 생겼어요(계획 회색 · 진행 중 파랑 · 완료 초록 · 실패 주황).
- **프로젝트 색** — 실험 머리의 [프로젝트]에서, 또는 새 프로젝트를 만들 때 색을 골라요. 목록과 고르기 메뉴에 색 점으로 보여요.
<!-- INMENTE_RELEASE:0.8.0:END -->

<!-- INMENTE_RELEASE:0.7.5:START -->
### inMente 0.7.5

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.7.5/inMente-Setup-0.7.5.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.7.5/inMente-0.7.5.apk)

- **실험 틀 만들기** — 기록 화면의 [틀로 저장]을 누르면 지금 기록의 변수 표 · 목적 · 실험 환경 · 주의사항이 채워진 틀로 남아요. 결과 · 해석 · 변동사항은 비워서 저장해요. 같은 이름이 있으면 [덮어쓰기]를 한 번 더 눌러요.
- **새 기록의 시작 내용** — [+ 기록]에서 기본 틀 · 저장한 틀 · 지난 기록 복사 중에 골라요. 지난 기록을 복사하면 표와 목적은 그대로, 결과 · 해석 · 변동사항은 빈 칸으로 가져오고, 프로젝트와 제목이 따라오고, 복사한 기록을 이전 기록으로 이어 둬요.
- 고르기 메뉴가 화면 왼쪽 밖으로 잘리던 것을 고쳤어요(실험 기록의 '이전 기록' 등). 항목이 많으면 메뉴 안에서 스크롤하고, 긴 이름은 말줄임으로 보여요.
- 구글 캘린더: 로그인할 때 늘 계정 고르기부터 떠요. 구글이 거절하면(403 등) 까닭과 할 일을 알려 줘요(예: Google Calendar API를 켜세요).
<!-- INMENTE_RELEASE:0.7.5:END -->

<!-- INMENTE_RELEASE:0.7.4:START -->
### inMente 0.7.4

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.7.4/inMente-Setup-0.7.4.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.7.4/inMente-0.7.4.apk)

- **실험 기록을 입력 칸으로** — 기록을 열면 마크다운 편집기 대신 소제목(목적 · 변인 통제 · 실험 환경 · 주의사항 · 결과 · 해석 …)마다 글 칸이 나와요. 적다가 1초쯤 멈추면 저절로 저장돼요. 파일은 전처럼 마크다운이고, 고친 소제목의 내용만 바뀌어요.
- **변수 설정 표** — 변수 · 값 · 단위를 칸에 바로 적고, [줄 더하기]와 ✕로 줄을 더하고 지워요. 표 아래에 메모도 적을 수 있어요. 이전 기록과 견주기가 이 표를 그대로 읽어요.
- 틀(templates 폴더)에 있는데 기록에 없는 소제목도 빈 칸으로 보여요. 마크다운을 직접 보고 싶으면 기록 화면의 [원문]으로 바꿔요(고른 쪽을 기억해요).
<!-- INMENTE_RELEASE:0.7.4:END -->

<!-- INMENTE_RELEASE:0.7.3:START -->
### inMente 0.7.3

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.7.3/inMente-Setup-0.7.3.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.7.3/inMente-0.7.3.apk)

- **구글 캘린더(읽기 전용 · PC)** — 일정 화면 위에 [구글 캘린더]가 생겼어요. 설정 → 구글 캘린더에서 한 번 로그인하면 내 캘린더와 공유받은 캘린더(장비 예약 등)가 모두 달력에 막대로 보여요. 보기만 하고, 고치기는 구글 캘린더 웹에서 해요. 필요 없는 캘린더는 설정에서 꺼요. 처음 한 번 Google Cloud에서 앱 등록이 필요해요(안내서: 저장소 docs/google_calendar_setup.md).
- **앱 아이콘이 이제 제대로 바뀌어요** — 0.7.1 · 0.7.2는 빌드가 아이콘이 바뀐 것을 알아채지 못해 실행 파일에 옛 아이콘이 들어갔어요. 이제 뇌가 가운데이고 InMente 글씨가 있는 아이콘이에요(작업 표시줄에 옛 아이콘이 남아 있으면 다시 시작하면 바뀌어요).
- **파일탐색기 옆 칸** — 제목 · 새 노트 · 찾기는 위에 고정되고, 노트 나무와 라이브러리만 스크롤돼요. 제목의 아이콘도 inLoco 로고로 바뀌었어요.
- **메모 찾기 결과** — 좁은 옆 칸에서 아이콘 단추가 제목과 겹치던 것을 고쳤어요. 제목은 줄을 바꿔 다 보이고, 아이콘은 카드 오른쪽 아래에 있어요.
- **메모를 열면 PDF도 나란히(설정)** — 파일탐색기 설정 → 노트 열기에서 켜면 논문 메모를 열 때 그 PDF가 옆에 저절로 열려요(기본은 꺼짐).
<!-- INMENTE_RELEASE:0.7.3:END -->

<!-- INMENTE_RELEASE:0.7.2:START -->
### inMente 0.7.2

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.7.2/inMente-Setup-0.7.2.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.7.2/inMente-0.7.2.apk)

- **실험 기록** — 왼쪽 메뉴의 실험에서 이론 · 실험 · 시뮬레이션 기록을 써요. 목록은 최근 날짜 먼저이고, 종류 · 프로젝트 · 상태로 거르고 제목으로 찾아요.
- **[+ 기록]** — 제목 · 종류 · 프로젝트 · 날짜를 고르면 그 종류의 틀(목적 · 변수 설정 표 · 변인 통제 · 실험 환경 · 주의사항 · 이전 실험과의 변동사항 · 결과 · 해석)로 기록이 만들어지고 바로 열려요. 프로젝트는 그 자리에서 새로 만들 수 있어요(projects.yaml에 더해져요).
- **기록 화면** — 위에서 종류 · 프로젝트 · 날짜 · 상태(계획 · 진행 중 · 완료 · 실패)를 바꾸고, 아래는 파일탐색기와 같은 편집기(편집 · 나란히 · 읽기 · 저절로 저장)예요.
- **이전 기록과 견주기** — 같은 프로젝트 · 종류의 바로 앞 기록(또는 직접 고른 기록)과 '변수 설정' 표를 맞대어 바뀐 값 · 새 변수 · 빠진 변수를 보여 줘요. 틀은 vault의 templates 폴더에 있고, 고치면 다음 기록부터 그 틀로 만들어져요.
- **달력이 갤럭시 캘린더처럼** — 할 일 · 내 일정 달력의 칸마다 막대로 보여요. 여러 날 일정은 이어진 날에 한 줄로 쭉 이어지고(주가 바뀌면 다음 줄에서 이어져요), 하루 종일 일정은 색을 채운 막대, 시각 있는 일정 · 할 일은 왼쪽 색 줄 막대예요. 칸이 모자라면 +N으로 알려요. 폰에서도 제목이 보여요.
- **폰에서 할 일 · 일정 · 기록 만들기 창이 위쪽 팝업으로** — 아래에서 올라오던 창은 입력칸이 화면 아래에 붙어 치기 힘들었어요. 이제 화면 위쪽에 글 높이만큼 뜨고, 키보드가 올라와도 가려지지 않아요.
- **논문 메모 찾기를 부드러운 모양으로** — 둥근 찾기 칸(지우기 단추) · 색이 드는 칩 · 카드를 누르면 열리고, 메모 위치 · PDF 위치 · 탐색기는 아이콘 단추로.
- **앱 아이콘에 InMente 글씨** — 비커 그림 아래에 이름이 함께 보여요.
<!-- INMENTE_RELEASE:0.7.2:END -->

<!-- INMENTE_RELEASE:0.7.1:START -->
### inMente 0.7.1

- [Windows Setup](https://github.com/tystarme/inMente_release/releases/download/v0.7.1/inMente-Setup-0.7.1.exe)
- [Android APK](https://github.com/tystarme/inMente_release/releases/download/v0.7.1/inMente-0.7.1.apk)

- **inMente를 처음 여기에 올려요.** 0.7.0까지 들어간 기능은 저장소 README의 '0.1.0 ~ 0.7.0 — 지금까지 들어간 기능'에 모아 두었어요.
- **내 일정** — 일정 화면 위의 [할 일 · 내 일정]으로 바꿔요. 한 달 달력에 일정이 보이고, 날을 누르면 오른쪽(폰은 아래)에 그 날 일정이 떠요. [+ 일정]이나 일정을 누르면 옆 창에서 제목 · 카테고리 · 시작 날 · 끝나는 날(여러 날 일정) · 시각 · 장소 · 설명 · 알림을 적어요. 여러 날 일정은 이어지는 날에 ↳로 보여요.
- **일정 알림** — 시각을 정한 일정도 할 일과 같은 알림 설정(켜기 · 미리 알림)으로 알려요. 일정마다 켜고 끌 수 있어요.
- 일정은 vault의 schedule 폴더에 글로 저장되고 동기화로 폰과 맞춰져요. 지운 일정은 [실행취소]로 되살리고, 같은 폴더의 '지운 일정'에도 남아요.
- 왼쪽 메뉴의 파일탐색기는 inLoco 로고, 일정은 inLista 로고로 바뀌었어요. 앱 아이콘의 뇌가 정가운데에 오도록 다시 맞췄어요.
<!-- INMENTE_RELEASE:0.7.1:END -->
<!-- INMENTE_RELEASES_END -->

## 0.1.0 ~ 0.7.0 — 지금까지 들어간 기능

이 저장소에 올리기 전(0.1.0 ~ 0.7.0)의 기능을 한데 모았어요. 0.7.1부터는 위의 릴리스 기록에 버전마다 쌓여요.

### 논문 파일탐색기

- **라이브러리** — PC의 PDF 폴더를 별명으로 붙여 두고(기기마다 경로가 달라도 같은 별명), 파일 나무와 폴더 타일로 봐요. 메모가 있는 PDF · 사본 · 논문 아닌 파일을 표시해요.
- **정리** — 노트 · 폴더를 끌어 옮기기(폴더째 · 되돌리기), 새 폴더, 이름 바꾸기, 휴지통으로 지우기, 마우스 앞/뒤 단추로 오가기, 우클릭 메뉴.
- **서지 가져오기** — 누를 때만 Crossref · OpenAlex에서 저자 · 소속 · 연도 · 저널 · 키워드 · DOI를 가져와 논문 메모에 적어요. DOI가 없으면 제목으로 찾아 고르거나, AI가 첫 쪽에서 읽어요. 폴더째 한 번에, 미분류 목록, [논문 아님] 표시.
- **PDF 보기 │ 메모** — 앱 안에서 PDF와 메모를 나란히 보고, 고른 글을 쪽 링크와 함께 메모에 인용해요. 인용하면 PDF에 형광펜이 칠해지고, 형광펜은 우클릭으로 지워요(원본 보관은 설정에서).
- **AI 메모 채우기** — Claude Code로 논문의 섹션을 가려 섹션마다 핵심 2–3문장을 메모에 채워요. 수치는 원문과 대조하고, 편집 중인 글에 이어 들어가요.
- **찾기** — 제목 · 저자 · 연구그룹 · 연도(범위) · 저널 · 키워드 · DOI · 메모 본문 · 파일 이름으로 골라 찾고, 결과에서 [열기] [위치로 이동] [탐색기에서].
- **자료 메모** — 서지가 없는 강의자료 같은 PDF에도 메모를 달아요. 메모는 어느 폴더에 두어도 알아보고, 폴더마다 메모 자리를 정할 수 있어요.

### 노트

- inLoco와 같은 마크다운 문법으로 읽고 써요(편집 · 나란히 · 읽기). 한글 입력, 목록 잇기, 저절로 저장.

### 일정 · 할 일 (inLista에서 옮김)

- **할 일** — 날 → 카테고리로 묶인 목록, 체크하면 아래로 미끄러져 내려가요. 제자리 더하기, 끌어 옮기기, 옆 창에서 고치기(날짜 · 카테고리 · 개요 · 장소 · 시각 · 알림).
- **보기** — 오늘 · 이번 주 · 저번 주~이번 주 · 이번 달 · 최근 며칠, 줄/열 배치, 한 달 달력, 주 띠, 찾기, 이번 주 할 일 모아 보기.
- **메모** — 할 일마다 메모(체크리스트 · 그림 붙여 넣기). 폰 inLista와 같은 파일이에요.
- **알림** — 시각을 정한 할 일을 PC · 폰에서 알려요(미리 알림, 할 일마다 켜고 끄기).
- **정리** — 카테고리 관리(차례 · 이름 · 색 · 숨기기), 휴지통(되살리기 · 보관 기간), 내보내기, 부딪힌 사본 합치기.

### 동기화 · 폰

- inMente 서버로 노트를 PC와 폰에 맞추고, 할 일 · 메모 그림은 inLista 서버와 주고받아요. 저장하면 곧, 화면에 떠 있는 동안 1분마다 맞춰요.
- 폰에서는 고른 폰 폴더에 vault를 두고(앱을 지워도 남아요), 뒤로 가기 · 제스처로 앞 화면에 가요.

### 설정

- 섹션마다 설정 페이지(파일탐색기 · 일정 · 실험 · 행정), 움직임(켬 · 줄임 · Windows 따름), AI 연결(Claude Code CLI), 동기화 로그인.
