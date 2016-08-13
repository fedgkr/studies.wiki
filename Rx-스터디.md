# 0. 목차

1. <a href="#1-%EC%8A%A4%ED%84%B0%EB%94%94-%EA%B0%9C%EC%9A%94">스터디 개요</a>
2. <a href="#2-ms%EB%8A%94-reactivex%EB%A5%BC-%EC%99%9C-%EB%A7%8C%EB%93%A4%EC%97%88%EC%9D%84%EA%B9%8C">MS는 ReactiveX를 왜 만들었을까?</a>


# 1. 스터디 개요

### 주제

Reactive Programming, ReactiveX, RxJS 

### 일정

2016.7.21 ~ 진행중

### 참여자

이두용, 김훈민, 문주영, 김태훈, 손찬욱, 주우영, 김대근, 정남훈, 양정윤

# 2. MS는 ReactiveX를 왜 만들었을까?(정리중)

## ReactiveX…?

사실 리액티브 프로그래밍에 대한 이야기를 들은 게 이번이 처음은 아니다. React가 처음 나오던 때도 리액티브에 대한 언급이 있었고, RxJS라는 녀석을 소개하면서도 그랬다. 그냥 옵저버 패턴으로 이벤트를 바인딩하는 API를 제공하는 녀석 정도겠거니하고 넘겼다. 대충 훑어봤는데 별로 새로울 게 없었다. 그러다가 최근 Angular2가 나오면서 RxJS를 내장했다고 하길래 조금 궁금해졌다.검색해봤더니 관련한 내용이 매우 많아서 뭐가뭔지 정신이 없다. 리액티브 프로그래밍? ReactiveX?

[공식 홈페이지](http://reactivex.io/intro.html)

ReactiveX는 옵저버블 시퀀스(observable sequence)를 이용하여 비동기와 이벤트 기반으로 프로그램을 작성할 수 있는 함수 세트를 제공하는 라이브러라고 소개한다. 오픈 소스이고 MS가 만들었다. ReactiveX를 이용하면 연속하는 데이터나 이벤트를 스트림으로 처리할 수 있고, 각각의 처리를 선언적인 방식으로 다양하게 조합할 수 있다고 한다. 음… 그렇군. 함수형 프로그래밍 방식에 옵저버 패턴을 엮어 놓은 뭐 그런건가? 그래서 무슨 문제를 해결한다는 거지? 궁금해졌다.

## ReactiveX는 어떻게 태어났을까?

### 2007. 12. 5, Live Labs Volta
- Volta는 .NET 언어와 라이브러리/개발도구를 이용하여 특정 어노테이션을 이용하여 선언적으로 코드를 작성하고 MSIL로 컴파일한다. 그러면 Volta가 만들어진 MSIL 안에 있는 어노테이션을 해석해서 다양한 환경에서 실행할 수 있게 보일러 플레이트 코드를 삽입하여 후처리를 한다. 이렇게 만들어진 MSIL을 브라우저 환경에서 실행하는 방식이다. 다양한 기술을 하나의 플랫폼 안에서 해결하여 기술 습득에 들어가는 비용을 줄이이는 것을 목적으로 한다. GWT(Google Web Toolkit)와 유사하지만 다른데, 에릭 마이어는 이를 GWT와 Volta는 사과와 오렌지 같다고 표현함. 같은 과일이지만 겉과 속이 다르다. Java -> JavaScript에 한정적인 GWT와 다르게 Volta는 좀 더 광범위(many to many)한 환경에 대응하려고 했다.
 - [Microsoft architect compares Volta and Google's GWT - ZDNET](http://www.zdnet.com/article/microsoft-architect-compares-volta-and-googles-gwt/)
 - [MS, 웹 애플리케이션 개발 킷「볼타」릴리스 - ZDNET Korea](http://www.zdnet.co.kr/news/news_view.asp?artice_id=00000039164019)
 - [Microsoft Live Labs의 Volta 프로젝트 CTP - MSDN](https://blogs.msdn.microsoft.com/bkchung/2007/12/06/microsoft-live-labs-volta-ctp/)
 - [진정한 웹다중Tier개발의 시작? VOLTA플랫폼](http://blog.lemonbrain.net/21)
- 웹의 특성상 자연스레 이벤트 기반 비동기 로직을 처리해야 일이 많았는데, 이를 해결하는 과정에서 Reactive Framework를 만들었다. 이후에 MS의 실험적 프로젝트였던 Volta는 어떤 이유로 종료되었고, 에릭 마이어는 Reactive Framework를 별도로 분리하여 프로젝트를 계속 진행한다.
    - 에릭 마이어가 Rx에 대해서 했던 말을 통해 목적한 바를 유추할 수 있다. 
    - "Of all the work I’ve done in my career so far, this is the most exciting. […] I know it’s a bold statement, but I really believe that the problem of asynchronous programming events has been solved."

### 2009. 11. 17, Reactive Extensions for .NET의 첫 릴리즈
    - [릴리즈 노트](https://blogs.msdn.microsoft.com/rxteam/2010/10/28/release-notes/) 참고
    - Silverlight 3 Toolkit에 탑재할 목적으로 릴리즈
    - 이전까지 Reactive Framework라는 이름으로 개발했지만 릴리즈시 제품명은 Reactive Extensions For .NET이었다. 자세한 맥락은 알 수 없으나, 이 글에 있는 Charles Torre라는 사람의 댓글을 통해 유추할 수 있다. Reactive Framework는 코드명이었고, .NET이 프레임워크였기 때문에, 이를 확장한다는 의미로 마케팅을 고려하여 Reactive Extensions로 이름으로 결정.
    
### 2010. 03. 17, RxJS 첫 릴리즈
RxJS가 만들어질 당시에는, JavaScript 환경에서 콜백 지옥을 완화할 Promise 같은 마땅한 대체 기술(Promises/A+가 처음 나온 게 2012년 12월 6일)이 없었다는 점에 주목하자. 인터랙션이 점점 복잡해지면서 이벤트 처리, XHR 요청 같은 비동기 행위가 뒤엉키기 시작했지만 이 당시까지는 감당할 만한 수준이었는지 콜백 지옥을 해결해야겠다는 문제 의식이 별로 없었던 것 같다. node.js가 등장하면서 이슈화가 많이 된 걸로 기억함.

###  2012. 11. 06, ReactiveX, 오픈 소스로
- [Reactive Extensions (Rx) is now Open Source](http://www.hanselman.com/blog/ReactiveExtensionsRxIsNowOpenSource.aspx)
- Rx .NET, RxJS, Rx++의 세 가지 버전 발표

## ReactiveX는 어떻게 문제를 해결하는가?

React Framework(Rx) first look을 보면 핵심을 잘 요약하고 있으며, 이 글을 통해서 Rx는 리액티브 프로그래밍을 기반으로 LINQ를 이벤트 처리까지 확장한다는 걸 알 수 있다.

### 리액티브 프로그래밍
1985, David Harel, Amir Pnueil의 On the development of reactive systems에서 처음으로 용어가 등장. Reactive Programming은 프로그램이 외부와 상호 작용하는 방식을 거꾸로 뒤집는다.

- pull-scenario
  - 프로그램이 외부 환경에 자원을 요청하는 방식
  - Interactive Program in Control
- push-scenario
  - 외부 환경이 프로그램에 자원을 밀어넣는 방식
  - Reactive Environment in Control
- Iterator와 Observer 패턴
  - Reactive Framework 개발팀은 Iterator와 Observer는 쌍대(Duality)관계에 있다는 사실을 발견함.
  - 쌍대성이란 A와 B가 있을 때, A에 성립하는 정리가 B에도 성립하는 성질. 한 마디로 본질적으로 같다는 뜻.
  - Iterator는 연속하는 데이터를 pull-scenario로 가져온다. Observer는 외부에서 데이터를 주입 받는(주로 이벤트로) push-scenario라고 볼 수 있다. 이벤트를 여러 번 호출하면, 연속하는 데이터를 주입할 수 있는데 이는 Iterator와 본질적으로 같다고 볼 수 있다. 이게 Reactive Framework를 구성하는 핵심이다.
  - 외부에서 프로그램으로 데이터를 연속적으로 밀어넣을 수 있는 인터페이스를 제공!

### LINQ To Events
- LINQ(Language Intergrated Query)는 에릭 마이어가 만든 통합 질의 언어. 에릭 마이어는 LINQ의 아버지로 불림. C# 3.0에 처음 등장했는데, 쿼리를 언어에 통합하여 코드 상에서 데이터를 질의할 때 SQL 쿼리처럼 표현할 수 있게 도와주는 일종의 문법 설탕이다. 이를 이용하면 컬렉션 데이터에 대한 복잡한 질의를 마치 SQL로 처리하는 것처럼 간결하게 변경할 수 있다.
- Rx는 LINQ를 Observable에 결합함으로써 연속하는 이벤트를 데이터 스트림으로 취급할 수 있는 인터페이스를 제공한다.
- [Your Mouse is a Database](http://queue.acm.org/detail.cfm?id=2169076)

## JavaScript 세상에 어떤 의미가 있을까?

이건 좀 써 보고 이야기를 하는 걸로.