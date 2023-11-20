# 프로젝트를 진행하면서 보면서 확인해야할 내용들

_git을 통한 형상관리의 중요성이 프로젝트의 중대한 영향이 있을 것이라 생각됩니다._

## 프로젝트 기획

이전에 했던 고민을 최대한 하지 않는 방식을 추구하기 위해서 아래와 같은 방식으로 진행했습니다.

1. [아이디어 창출](https://yusangseo.notion.site/project-setting-71230ce456de4b83a2078ceb44350cff?pvs=4)
2. [기능명세서 작성](https://docs.google.com/spreadsheets/d/1Gdso16CIgfH8NdSn_XVVJdSkFZI1RWmP8x85fnLa1I0/edit#gid=0)
3. [디자인 작성](https://docs.google.com/presentation/d/1Hhgg1ySAqfGYolQ8NIYSWIS_LpmfvXvblqtgXV5fum8/edit#slide=id.p)
4. [프로젝트 진행 및 일정 관리](https://github.com/users/vlvksbdof1234/projects/1)


명확한 기능을 정의해내지 않는다면 문제점이 발생합니다.

1. 디자인과 코드 작성 단계에서 기능 기획 단계로 돌아가게 된다.
2. 기존 기능과 겹치거나 비슷한 기능을 만들게 된다.
3. 팀 내 역할 분담의 단위를 고려하기 어려워진다.

위 문제점을 피하기 위해서 기능명세서를 최대한 상세하게 작성했으며, 그 이후에 프로젝트를 진행하기 시작했습니다.

## 프로젝트 진행

### 1. git branch policy

    ### i) issue number로 branch naming
간결하게 issue에서 생성되는 issue number을 branch 이름으로 지정하여 사용하는 것으로 생각했으며, [git-flow](https://techblog.woowahan.com/2553/) 방식이 일반적으로 많이 쓰지만 프로젝트의 규모를 생각했을 때, 현재의 방식이 가장 적합하다고 판단되었습니다.

    ### ii) branch protection
일반적으로 main(default) branch에는 pull request를 통하지 않고서는 merge를 막아두는 편입니다. 따라서 main에 merge를 하기 위해서는 pull request를 통한 팀원의 승인이 필요합니다.


### 2. CI/CD with git action

    ### i) CI
프론트엔드 프레임워크를 사용하다보니, TDD를 위한 테스트 코드 작성이 적습니다. 수업 내용 때 배운 테스트 코드를 react환경에서 jest를 적용할 생각입니다.
ref. [jest with react](https://brick-house.tistory.com/26)

    ### ii) CD
web app 프로젝트이다보니, [애자일 방법론](https://www.incodom.kr/%EC%95%A0%EC%9E%90%EC%9D%BC_%EB%B0%A9%EB%B2%95%EB%A1%A0)을 도입하는 것이 좋다고 생각들었습니다. 클라우드의 비용이 부담되어 무료 서비스가 되는 heroku로 서비스 배포를 생각하고 있습니다.
ref. [CI/CD](https://tecoble.techcourse.co.kr/post/2021-08-14-ci-cd/)

