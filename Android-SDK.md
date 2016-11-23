# Android SDK  

## View
안드로이드에서 GUI를 담당하고 있으며 레이아웃보다 작은 컴포넌트다.  
가지고 있는 메서드는 굉장히 많으며 자주 쓰이는것을 보겠다.
<pre><code>

.getHeight() //뷰의 Y축 값을 반환한다.
.getWidth()  //뷰의 X축 값을 반환한다. 

</code></pre>
## ObjectAnimator
프로퍼티 애니메이션을 사용하고자 할 때 쓰는 객체다.  
용례는 다음과 같다.  
<pre><code>
.ofFloat(View v, <"애니메이션의 종류">, float parameter);
.start() // 애니메이션 실행 -> 그러나 만약 AniSet이 필요하다면 AnimationSet에서 Start()해야한다.
.setDuration(long Duration) // 애니메이션 실행기간을 정의한다. 단위는 밀리세컨드
.setStartDelay(long Duration) // 애니메이션 실행전에 갖는 딜레이를 설정한다.
.setInterpolator(new Interpolator Instance);
</code></pre>

#### 보간의 종류
1. LinearInterpolator                  일정하게 진행이 된다
2. AccelerateInterpolator              점점 속도를 더해가며 빠르게 진행한다
3. DecelerateInterpolator              점점 느리게 진행한다
4. AccelerateDecelerate_interpolator   accelerate/decelerate 동시적용 된다.
5. AnticipateInterpolator              시작위치에서 조금 뒤로 이동햇다가 이동
6. OvershootInterpolator               도착위치를 조금 지나쳣다가 도착위치로 이동
7. AnticipateOvershootInterpolator     anticipate/ overshoot 동시적용 된다.
8. BounceInterpolator                  도착위치에서 팅기는 효과를 준다.
9. CycleInterpolator                   애니메이션을 반복한다.

#### ofFloat의 옵션
1. translationX  X방향으로 움직인다. 방향과 거리는 일반 평면좌표계를 생각하면된다.  
2. translationY  Y방향으로 움직인다. 방향과 거리는 일반 평면좌표계를 생각하면된다.  
3. rotation      회전한다. 방향과 각도의 크기는 시초선에서 시작하여 반시계 방향으로 증가한다.
4. scaleX        뷰의 크기가 가로축으로 증가한다.
5. scaleY        뷰의 크기가 세로축으로 증가한다.

## AnimatorSet
프로퍼티 애니메이션을 사용하는데 여러개의 액션을 같이(동시에) 실행하고 싶을때 사용한다.
대부분 ObjectAnimator와 같지만, 다른점이 있다. 용례는 다음과 같다.

<pre><code>
.ofFloat(View v, <"애니메이션의 종류">, float parameter);
.playTogether(Animator... items)
// 애니메이터 배열을 받아서 한데 묶는다. 
// 주의할 점은 액션과 딜레이 설정이 다 끝나고나서 다음 함수를 호출해야 한다는점?
.start() // 애니메이션 실행 -> 그러나 만약 AniSet이 필요하다면 AnimationSet에서 Start()해야한다.
.setDuration(long Duration) // 애니메이션 실행기간을 정의한다. 단위는 밀리세컨드
.setStartDelay(long Duration) // 애니메이션 실행전에 갖는 딜레이를 설정한다.
.setInterpolator(new Interpolator Instance);
</code></pre>

## 

