어제 찬욱 님의 질문은 이러했다.

ReactiveX에서 Observable과 Observer의 구독 관계는 이렇게 표현할 수 있다.

```
Observable.subscrbe(Observer)
Observable아, Observer를 구독해라
```

그런데 실제로는 Observable이 Observer를 구독하는 게 아니라 Observer이 Observable을 구독하기 때문에 이러한 인터페이스는 사람이 사고하는 방식이랑 흐름이 반대로 되어있어 어색하다. 이 보다는 Observer.subscribe(Observable)이 더 자연스럽지 않은가? 왜 이렇게 만들었을까?

업무가 바빠서 대충 보고 넘겼다가, 집에 가는 지하철에서 다시 곱씹어봤다. 문득 한 가지가 궁금해졌다.


### 왜 subscribe to가 아니고 subscribe일까?

구독하다는 subscribe to인데, 왜 메서드명을 subscribeTo가 아닌 subscribe로 한 걸까? 뭔가 냄새가 난다. 구글링을 통해서 subscribe가 자동사로 쓰일 때와 타동사로 쓰일 때 의미가 좀 다르다는 사실을 알았다.

자동사로 쓰일 때는, a가 b를 구독하다와 같은 뜻으로 to와 함께 붙어서 [구독자] subscribe to [구독대상]의 형태로 주로 쓰인다. 아마 가장 많이 쓰이는 형태인 거 같다. 영어를 잘 모르는 나도 알 정도니 말이다.

```
I subscribe to RSS
나는 RSS를 구독한다.
```

이와는 다르게 흔치는 않지만 subscribe가 단독으로 쓰이는 경우가 가끔 있다. 이 때는 타동사로 해석할 수 있다고 한다.

```
I subscribe you to RSS
나는 너에게 RSS를 구독하게 했다.
```

타동사로 해석하면 a가 b에서 ‘구독, 서명, 약속 등을 하도록 시키다'는 의미로 쓰일 수 있다.
subscribe의 타동사적 용법에 초점을 맞춰서 위에서 언급했던 아래의 인터페이스는 다시 보자.

```
Observable.subscrbe(Observer)
```

여기에 담긴 구현자의 의도는 아마 이게 아니었을까?

```
Observable subscribe Observer (to me).
Observer에게 너를 구독할 것을 요청해라.
```

그러고보니, RxJS의 공식 문서에도 subscribe를 이렇게 표현하고 있다.

```
Rx.Observable.prototype.subscribe
: Subscribes an observer to the observable sequence.
```

자연어에 가까워지려 부단히 애쓰는 프로그래밍 언어이지만 여전히 부족함을 느낀다. 구현자의 의도를 코드에 온전하게 담는다는 게 결코 쉬운 일이 아니다. 자주 다른 해석의 여지가 남는다. 그래서 애써야 한다. 

어쨌든 여기까지 생각하고나니 subscribe 메서드의 인터페이스는 별로 어색하지 않다. 다만 이게 좋은 설계인지는 잘 모르겠다. Observer와 Observable의 위치를 서로 바꿀 수도 있지 않았을까? 그러면 관계가 더 명확하지 않았을까?

```
Observer.subscribeTo(Observable)
Observer야 Observable을 구독해라.
```

너무 한국어 방식으로 사고하는 문제인가? 그래서 한 가지가 더 궁금해졌다.

### 왜 Observable.subscrbe(Observer)일까?

Observable과 Observer의 위치를 서로 뒤집어 봤다. 우선 설계가 구려진다는 건 바로 알겠다.

```
Observer.subscribeTo(Observable)
```

Observer가 인스턴스가 되어야 한다는 부담이 생긴다. callback 같이 가벼운 방식으로 관계를 엮기 어렵다. 어떻게 우회할 방법이 있지 않을까? 음, 내 깜냥은 여기까지다.

이렇게 정리하고 넘어가려다가 한 가지가 번뜩 머리에 떠올랐다. 

리액티브 프로그래밍. 

리액티브 프로그래밍의 관점에서 이 둘의 관계를 바라보면 어떤 느낌일까?

리액티브 프로그래밍은 외부에서 안(push scenario)으로 데이터를 밀어주는 방식을 지향한다. 안에서 밖(pull scenario)으로 데이터를 요청하는 기존의 절차형 프로그래밍 방식과 다르다. 내가 환경을 제어하는 것이 아니라, 그저 변하는 환경에 맞춰 내가 반응할 뿐이다. 이런 사상을 적용하면 데이터가 오가는 흐름이 거꾸로 뒤집어진다.

좀 더 쉽게 우리 말로 풀어서 표현하자면, observer가 데이터를 구독하는 게 아니라, Observable이 observer에게 데이터를 밀어넣어 주는 셈이고, observer는 앉아서 그저 받을 뿐이다. observer는 데이터가 흐르는 과정 중 어딘가에 위치하다가 넘어온 데이터를 낼름 꿀꺽하는 수동적인 녀석이다.

따라서 이런 개념을 잘 드러내기 위해서 Observable, 즉 데이터 스트림이 주체로 등장하는 것이 유리하지 않았을까?