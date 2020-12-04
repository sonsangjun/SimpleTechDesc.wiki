# 0. 환경

>Angular9, Morpheus(EclipseIDE기반), AndroidStudio3.6(모피어스 컨버팅Ver) <br>
>공급자 : 라온시큐어

<p>

# 1. 참고
|명칭|설명|
|----|----|
|(공란)|(공란)|

<p>

# 2. 내용

<p>

# 3. 문제

## OneGuard 정책이 계속 '업무'정책으로 남아있음.
### 해결책-1
> 구체적인 증상 한가지를 예시로 들면, <br>
> App가 종료되었음에도, Bluetooth, 화면Capture 등등이 불가능한 상황이다.<br>
> 이에 일단, OneGuard에 대한 설명을 먼저 하고 해결책을 기술한다.<br>
> <br>
> OneGuard의 정책은 '업무정책', '기본정책' 두 가지가 존재한다. <br>
> 헌데, 대부분 OneGuard가 적용된 App는 App가 종료되거나, 백그라운드로 상태가 변경되면<br>
> 일반적으로 '업무정책'->'기본정책'으로 변경된다.<br>
> <br>
> 그런데, 간혹 '업무정책'이 스위칭 되지 않는 문제가 발생한다.<br>
> 이 경우, 방금 종료했던 App을 다시 열어서 그 App를 정상종료하면 문제가 대부분 해결된다.<br>
> (이유가, 대부분의 App onDestroy에 App종료에 대한 코드가 정의되어 있기 때문이다. <br>
> (OneGuard같은 경우는 release() 함수가 존재한다.) <br>
> <br>
> release()함수 호출시에도 종료가 되지 않는경우는 아래 항목을 참고하면 된다.<br>
> `[2020기록] 모바일 앱 개발 (Angular9, Morpheus)` <br>

### 해결책-2
> Android App가 종료됨에도 onDestroy가 호출되지 않는 경우가 있다.<br>
> 이 경우, Morpheus기준.<br>
> BaseActivity의 finish를 Override한다. <br>
> 안에 안드로이드 마무리 작업 코드를 작성하면 된다.<br>
> 여기서는 logoutOffice() 같은 OneGuard 종료조치 코드를 작성한다. <br>