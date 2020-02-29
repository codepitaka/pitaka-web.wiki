# 2020.02.29. 회고
## 한 일
- review app 관련 CORS 해결
  - review app이 생성될 때마다 settings에서 config를 가져오도록 수정.
- [PR32: gopherjs,vecty 코드로 옮겨가기에 앞서서 gopherjs,vecty를 사용하기에 적합하도록 프론트 환경을 재설정한다.](https://github.com/codepitaka/pitaka-web/pull/32)
- 앞으로의 향방에 대한 의사결정.
  - vecty를 테스트할 때 rendering 기법(server side rendering) 필요하지만 아직 vecty에서 [미지원](https://github.com/gopherjs/vecty#current-status).
  - 따라서, 관련 기술을 앞으로 계속 찾아보거나 만들어보기로 하고, 일단은 js로 테스트 코드 작성 시작.
- Fuck off corona19 !

# 2020.02.09. 회고
## 한 일
- 지난 작업 merge

## 아직 못한 일
- CORS 해결
 - 이해는 되었는데, RAILS에서 처리하는 과정에서 문제가 생긴다.
   - travis test가 안돌아간다. travis host는 어떻게 확인할 수 있는지 알아봐야한다.
   - review app에서 host설정이 어렵다. 환경변수로 계속 넣어줘야 하나?

## 아쉬운 일
- 개발을 하다보면, 어디까지를 한 덩어리로 봐야할 것인지 아직 머리 속에 잡혀있지 않아 커뮤니케이션 상에 불편을 겪는다.
 - 왜 그럴까 생각해보면, 예를 들어, create 페이지를 만든다고 할 때, post method와 patch method를 사용해야 한다는 점을 깨닫는다. -> 그 문제를 처리하는 과정에서 db에 cors를 처리해줘야 한다는 점을 확인하여, cors 처리를 한다. -> cors 처리를 완벽하게 하려면 review app과 travis test를 돌리는 문제까지 해결해야 한다는 점을 깨닫는다. -> Config를 잘 처리해서 이 문제의 모든 상황을 처리할 수 있다는 점을 깨닫는다 -> 점점 PR의 덩어리가 커진다. -> 문제는 단번에 해결이 안된다. -> test도 모두 fail하는, 올리지도 내리지도 못하는 덩어리만 큰 PR을 coworker가 확인하고 화를 낸다. -> 서로 화가 난다.ㅋㅋ
 - 어디서 잘라야 가장 아름다운 PR덩어리가 될 것인지 생각을 했었지만서도, 그 어디서도 자르게 되면 덩어리를 완성시키지 못할 것이라는 아쉬움에 못짜르고 덩어리를 점점 키워가며 stale상태를 유지시켰다.
 - 무엇이 문제였을까 생각해보면, '완벽하게 완성'된 하나의 기능을 만들고자 한 것이 패착이었던 듯 싶다.
 - 대신, 'divide and conquer'를 시도했더라면, 지금처럼 origins를 *로 두고서 진행했어야 잘 구분된 PR을 만들 수 있지 않았을까 싶다. 추가로 해야할 사항들을 TODO로 처리하고서, 해당 TODO를 이번처럼 issue로 바로 처리했더라면, 앞으로는 이와 같은 문제를 피할 수 있지 않을까 싶다.

# 2020.02.02 회고
### 한 일
- [웹 auto save editor draftPR](https://github.com/codepitaka/pitaka-web/pull/22)
- [서버 update, create 요청 처리](https://github.com/codepitaka/pitaka-server/pull/18)

### 아직 못한 일
- 유저가 draft post에서 버튼 누르면, 해당 데이터 정보를 에디팅 창에서 열어주는 것.
- CORS 처리

### 협업 필수 사항
- blog id관련 URL을 어떻게 짤 것인지 좀 더 생각해보기로 해요.
- 제가 대화할 때, `질책`과 `토의` 구분을 잘 못하는지 궁금한 생각이 슬쩍 드는데, 저는 문제 책임 파악보다는, 문제 해결 중심으로 이야기가 되면 좋을 듯 싶어요.

# 2020.01.26 회고
### 계획했던 일: 모두 못함.
- [ ] css/html 체계적으로 관리할 수 있는 방법 찾기.
- [ ] code snippet 쓸 수 있는 패키지 있나 찾아보기.

### 추가로 한 일
- [x] RoR 튜토리얼 시작
- [x] Web Templates 및 Func Refactoring
- [x] Web 환경 자동 설정 .sh파일 작성
- [x] JS기반 WYSIWYG Editor Quill, Trix 확인.
- [x] backend에서 api를 받아서 front에 연결.
- [x] bug 해결. [Issue On Bug](https://github.com/codepitaka/pitaka-web/pull/17)

### 개선할 점: 협업.
- 계획하고 있는 일들에 대해, 어떤 계획을 가지고 있는지 공유하기.
- 상대방이 하고있는 작업에 개입할 때에는, 사전에 언질 주기. 내 의도와 무관.

### 협업 공유사항
- 작은 자축을 하고 싶네요. 드디어, 헤로쿠에 잘 안착시켰습니다.
- 저번에 이야기했던 소나도 언젠가 적용해보면 좋겠다는 생각이 스칩니다.

### 학습 공유사항
- 버그 처리 이슈로 대신하겠습니다.

### 다음주 계획사항
- [ ] css/html 체계적으로 관리할 수 있는 방법 찾기.
- [ ] code snippet 쓸 수 있는 패키지 있나 찾아보기.
- [ ] /Edit을 어떻게 처리할 것인지, 계획잡고, Wiki에 작성 후, 공유.
- [ ] /Edit 마일스톤 스프린트.
- [ ] 추가적인 계획 milestone에 넣어두기.
- [ ] RoR에서 API하나 만들어보기.
- [ ] RoR 튜토리얼 완성하기.
- [ ] slice에 대해 깊이 학습하기.


# 2020.01.19 회고

### 계획했던 일: 모두 마무리.
- [x] go modules와 gopath의 경로가 달라야만 하는 이유 이해하기.
- [x] go local import 방법 이해하기.
- [x] /posts, /edit/posttitle 페이지를 만들어두기.
- [x] travis CI 활용하기.
- [x] heroku에 배포하기.

### 추가로 한 일: 2가지 제외 모두 마무리.
- [x] reflex를 활용해 auto-recompile 환경 마련하기. [reflex $(cat ../.reflex) -- go run router.go]
- [x] test code 붙여서 v 0.0.1 풀리퀘 날리기.
- [x] tmpl 쪼개서 관리하는 방법 찾고, 만들기.
- [x] WSYIWYG 패키지 있나 찾아보기. -> 따로 없음.
- [x] code linter 붙이기.
- [x] error handling code 붙이기.
- [x] git kraken 활용해보기. 
- [x] chullino/ 에서 codepitaka/로 migrate 하기.
- [x] travis에 coveralls.io 붙이기.
- [ ] css/html 체계적으로 관리할 수 있는 방법 찾기.
- [ ] code snippet 쓸 수 있는 패키지 있나 찾아보기.
- [ ] backend에서 api를 받아서 front에 연결해보기.

### 개선할 점
- 커뮤니케이션에서 종종 충돌이 있다. 크지는 않지만, 꽤 잦다. 그래도 굴러가니 좋다. 근데, 규칙이 마련되면 좋겠다. 서로가 서로에게 원하는 것 2가지 정도를 공유하고, 반드시 지킬 수 있으면 좋겠다. 나는 자유도 높은 개발환경을 선호한다. 최소한의 약속을 제외하고서는 서로가 원하는 것을 마음꺼 해보는? 그런 의미에서 내가 반드시 지켜야만 하는 약속/규칙 등이 명시화되면 좋겠다는 희망을 가지고 있다.
  - 내가 칭찬에 박한 편이라고 생각하는데, 좀 더 팀워크를 끌어낼 수 있는 방식으로 커뮤니케이션을 할 수 있으면 좋겠다.
    - 종종 내가 예민하게 말하고 있다는 판단이 들 때, 상대방의 제안에 군말(근데, 하지만 등등)없이 yes해보곤 하는 노력 중이다.
      - 예를 들어, public organization을 선택했을 때 그렇게 했다.
      - 이 밖에도 언제 상대방이 가장 필요를 느끼는지, 이야기해보고 알 수 있으면 좋겠다.
  - 현재 환경설정에 대한 피로도가 높은 편이라는 판단이 든다. 1.20일부로 환경설정에 대한 것들이 모두 마무리되길 원한다. 이제 코드짜야지. 
    - 하지만, 아직 코드 주고 받는 경험도 별로 못한터라, 2주 정도 더 핑퐁을 주고 받아야할 듯 싶다.
  
### 협업 공유사항
- 훗날, backend 쪽 배포에 필수적이지 않은 코드들을 정리할 수 있으면 좋겠다.
- 내가 원하는 것은 필수적인 부분을 제외하고 코드상-협업상 디펜던시 걸리는 것이 최소화되면 좋겠다는 점이다. 이 희망과 다빈의 의견이 충돌할 때가 많았던 듯 싶다.

### 학습 공유사항
(1)go에서는 import를 어떻게 할 수 있나요?

import를 하는 방식은 local import와 remote import 두 가지로 나눌 수 있습니다.
local import는 (1) GOROOT경로를 통해, (2) GOPATH경로를 통해, (3) GOMODULES경로를 통해 가능합니다.
remote import는 (1) github경로를 통해, (2) mercurial경로를 통해 가능합니다.

(2) 어떤 순서로 import의 경로를 찾나요?
- go 환경변수 `GO111MODULE`의 값이 off인 경우, 
  - vendor tree (if it exists)
  - GOROOT
  - GOPATH (from left to write)
- go 환경변수 `GO111MODULE`의 값이 on인 경우,
  - GOPATH에 전혀 관계없이 Go modules의 방식대로 동작합니다.
- go 환경변수 `GO111MODULE`의 값이 auto인 경우,
  - GOPATH/src 내부에서의 go 커맨드는 기존의 방식대로, 외부에서의 go 커맨드는 Go modules의 방식대로 동작.


> ...the go command enables the use of modules when the current directory or any parent directory has a go.mod, provided the directory is outside $GOPATH/src. (Inside $GOPATH/src, for compatibility, the go command still runs in the old GOPATH mode, even if a go.mod is found. See the go command documentation for details.)

(3) go를 이해하는 데에 있어서 패키지, 모듈, 레포 이 세 가지의 의미를 숙지해두면 좋습니다.
 - 패키지는 .go파일이 담긴 디렉토리를 의미합니다.
 - 모듈은 패키지들의 집합입니다.
 - 레포는 모듈들의 집합입니다.

(4) GOPATH와 GOMODULES의 관계를 숙지해두면 좋습니다.
 - GOPATH로 단일관리하는 것이 GO의 기본정신이었습니다. 하나의 디렉토리에서 모든 프로젝트를 관리합니다.
 - 그 과정에서 프로젝트별 관리에 대한 니즈가 있었습니다. 다른 언어에서들은 이를 왠만큼 지원했었는데 Go에는 없었어요.
 - 공식 지원이 없으니, glide나 등등의 외부 패키지로 모듈관리를 지원했어요.
 - 그러다가, go v 1.11 때 모듈관리 지원 기능 Go Modules가 생깁니다.
 - go.mod 파일에 해당 모듈에서 사용하는 모듈들이 버전과 함께 명시되었습니다. go.sum은 검증파일이구요.

### 다음주 계획사항
- [ ] css/html 체계적으로 관리할 수 있는 방법 찾기.
- [ ] code snippet 쓸 수 있는 패키지 있나 찾아보기.


---


# 2019.01.12 회고

### 계획했던 일
- [x] go hello world tutorial하기
- [x] go router 만들기
- [ ] netlify에 배포하기

### 왜 다 못했나?
---
 - 특히 다음 세 가지 문제지점에서 시간을 많이 쏟음.
   - 첫째, gopath와 go modules 사이에서 경로 설정하는 시간이 오래걸렸음.
     - gopath는 다운받는 패키지를 관리하는 저장소.
     - go modules는 다운받은 패키지의 버저닝을 관리하는 스크립팅.
     - 이 둘 사이를 이해하고, 적절하게 경로를 설정하는 데에 있어서 꽤나 시간이 많이 걸렸음.
     - 특히, go modules의 init 위치는 gopath의 경로와 달라야한다는 점을 이해하게 되었음.
     - 이 문제는 해결했고, 해결책도 readme.md에서 확인할 수 있으므로, 이제는 괜찮음.
     - 다만, 왜 go modules의 init 위치와 gopath의 경로가 달라야만 하는지 이해할 필요가 있다고 봄.
    
   - 둘째, local same dir에 있는 .go 파일을 import하는 방법을 찾느라 시간이 오래걸렸음.
     - 시간을 가장 많이 쏟았음.
     - 이 문제는 여전히 모르겠음. 다음주 중에 이 문제를 해결해야 함.
     - go언어가 github을 적극적으로 사용하던데, 그렇게 비싼 방식으로 import해야 하나 궁금.
     - 다음주 중으로 import관련 go document를 일독할 예정.
     
   - 셋째, web framework를 이것 저것 시도해보느라 시간을 쏟음.
     - 그래봤자 라우터만 사용해봤지만, echo, gin, httprouter, net/http 등을 시도함.
     - 벤치마크상 httprouter가 가장 빠르다는 평이 있었고, httprouter기반으로 만든 프레임워크가 gin.
     - 그래서 web framework는 gin을 사용하기로 결정함.
     - 로거 등 middleware를 사용할 수 있어서 좋았음.
---
 - go언어로 netlify에 배포를 잘 안한다고 하길래 당황함.
   - netlify는 JAM stack 전용 static web app hosting site.
     - JAM이라 함은, Javascript, Apis, Markups를 뜻함. 자바스크립트 기반으로 만든, SPA앱을 위한 호스팅 사이트라는 것.
     - 그런데, 이번에 만든 사이트는 JAM도 아니고(Javascript가 아니라 Go니까), SPA도 아님.
     - 어떻게든 netlify에서 배포할 수 있는 편법이 있긴 한데, 좀 복잡해서 그렇게까지는 필요 없을 듯 싶음.
 - go web app은 Heroku로 배포한다는 얘기를 들어서, 다음주에 그쪽으로 다시 시도해볼 예정. 
---

### 협업 관련하여 이야기할 것들.
 - 돈, 돈, 돈! 12500원이 아까워서 권리를 못찾는다니 참 아쉽더군요.
 - 일단 슬랙으로 모든 알림들이 오는 식이니, 일원화는 되어서 다행입니다.
 - 팀원의 저장소에 기생하는 느낌은 별로더군요. 돈내기 싫은데 프라이빗한 팀플레이를 하고 싶다? 레포 따로 가는 수밖에 없겠어요.
 - 슬랙 연락이 어려울 때 어떻게 해야 할까 싶은데요. 연락에 대한 최소한의 약속? 같은 걸 해두면 좋겠다는 생각이 들어요. 
    - 하루에 한번은 본다, 이틀에 한번은 본다 뭐 이런..? 러프하긴 하지만요.
 
### 학습관련 공유사항
 - go를 어떻게 설치해야 하는 것인지 물어본다면, 알려줄 수 있음.

### 다음주의 계획사항
- [ ] go modules와 gopath의 경로가 달라야만 하는 이유 이해하기.
- [ ] go local import 방법 이해하기.
- [ ] /posts, /edit/posttitle 페이지를 만들어두기.
- [ ] travis CI 활용하기.
- [ ] heroku에 배포하기.