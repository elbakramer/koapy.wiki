Naive datetime 를 timezone-aware 로 최대한 대체하는 과정에서 pendulum 을 써볼까 했는데 힘들 것 같다.

그 이유중에 하나는 pendulum 이 pandas 와 호환성이 떨어지고 이것에 대한 디버깅이 너무 어렵더라..

일단 현 상황은 양쪽 다 적극적으로 관련된 내용에 대한 수정을 할 의지가 없어보임.

기존에 pandas 는 pytz 와 dateutil 쪽과의 호환성에 대한 안정성은 입증된 듯 보이니 이쪽을 위주로 사용하고, pendulum 은 최소한 외부 디펜던시가 없게끔 사용하자.

아래는 관련 PR 및 링크된 이슈 참고

https://github.com/sdispater/pendulum/pull/485