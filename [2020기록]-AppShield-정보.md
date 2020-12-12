# 0. 환경

>Angular9, Morpheus(EclipseIDE기반), AndroidStudio3.6(모피어스 컨버팅Ver) <br>
>공급자 : 한컴위드 

<p>

# 1. 참고
|명칭|설명|
|----|----|
|ErrCode 19999| 원인불명, 이건 엔지니어 호출필요하다. 만약, 검증이 잘되고 운영에서 말썽이라면 검증 파일을 가져다 쓰면 된다.<br>엔지니어 실제 조치사항<br>(2020.11.30)이 경우 조치는 되었으나, 검증은 단일서버이고, 운영이 이중화 서버일 경우 `세션 공유문제`가 발생할 수 있다. 아래 참고<br>|

<p>

# 2. 내용
## 개요
> 일반적으로 Native에 코드를 구현하고, WebView의 특정시점에 해당 함수를 호출한다. (JavascriptInterface) <br>
> 물론, App이 동작하자마자 실행해도 되긴 하는 것 같은데, <br>
> 위와 같이 하는 이유가 WebView상에서 흐름을 제어하기 위해서 인걸로 보인다.<br>

## 동작구조.

```xml
앱실드는 1차인증, 2차인증을 거쳐 이놈의 APP가 정상적인 놈인지 체크한다.

////////////////////////////////////////////////////////////////////////////////////////
*1차인증 

 [안드로이드Native] <--> [AppShield WAS]

 1. 안드로이드Native에서 앱실드 서버를 통해 자신의 정보를 보낸다.
 2. 앱실드 서버는 자신 서버에 등록된 정보와 대조한다.
    앱버젼, APK, SO파일 해시값 비교등을 진행한다.
 3. 대조결과를 안드로이드Native에 전송한다.

 4. 안드로이드Native에서 
 4.1. 성공시.
      서버로부터 sessionId, token값을 받는다.
      1차인증에서 끝난다면 그냥 가지고 있으면 되는 값이지만,
      2차인증을 진행한다면 두 값을 이용해 2차인증을 진행한다.      

 4.2. 실패시. 
      변조된 앱이라 판단한다.
      이후과정은 회사정책에 따른다. (종료하던가, 앱을 다시 받도록 조치한다거나...)


////////////////////////////////////////////////////////////////////////////////////////
*2차인증

 [안드로이드Client/Native] <--> [Biz Was] <--> [AppShield Was]

 (# 안드로이드Client/Native라 적어놓은 이유는, 일반적으로 Client에서 처리하지만, 간혹 Native에서 처리하기를 원하는 고객이 존재하기 때문이다.)

 1. 1차인증에서 받은 값인 SessionId와 token을 [Biz Was]로 전송한다.
 2. [Biz Was]서버에서 [AppShield Was]에게 SessionId와 token값을 전송한다.
    이는 제3자를 통해 이놈의APP가 정말 진또배기인지 체크하기 위해 진행하는 과정이다.
 3. [AppShield Was]에서 두 값을 확인하여 정말 자기가 발행한게 맞는지 체크한다.
 3.1. 발행한게 맞다. (XASSecondaryAuth.checkToken is OK)
      Client에게 정상이라는 메시지를 보낸다.
      Login등의 다음 프로세스를 진행한다.

 3.2. 내가 발행한게 아니야. (XASSecondaryAuth.checkToken is FAIL)
      Client에게 비정상이라는 메시지를 보낸다.
      그리고, 회사정책에 따라 다음을 진행한다. ( 앱을 죽이거나, 새로 받거나...)

```

<p>


# 3. 문제
## SO 파일 변조문제. (APK빌드마다, SO파일등록문제)
> AppShield 사용시, <br>
> APK를 생성할때마다, SO파일도 같이 등록해야하는 문제가 존재하면<br>
> build.gradle 파일을 수정할 필요가 있다. <br>
> <br>
> APK 빌드시, SO 파일을 예외처리 하지 않으면, SO파일도 건드리는 모양. <br>
> 이로인해, SO파일이 수정되어 난독화체크시 다른 파일로 인식해버린다. (Hash가 바뀌는 걸로 추측) <br>
> <br>
> 해결법은 SO파일을 빌드시 예외로 조치한다.<br>
> <br>
<p>

```xml
// build.gradle 정의

android {

...

 packagingOption{
  // 예시1, 대상 파일이 여러개라면 그 만큼 입력하면 됨.
  // App가 지원범위가 32bit, 64bit등등이라면 armeabi, armeabi-v7a, arm640v8a...
  // 정말 여러개가 될 수 있다.
  doNotStrip '*/armeabi/libXAS_jni.so' 

  // 예시2, 그래서, `난 잘 모르겠고, 그냥 so는 하지마.`라면 이와같이 한 줄만 입력하면 된다.
  doNotStrip '**' 

 }

...

}

```
위와같이 작성시, so파일은 빌드시 변경예외처리된다. 그에 따라 Hash도 바뀌지않고, <br>
난독화 체크시 동일한 파일로 인지되어 따로 so를 올리지 않아도 변조로 걸리지 않는다.<br>

<p>

## ALLATORIxDEMO 문제
>보안키패드 등 JavascriptInterface 사용 Class의 메소드 접근이 불가능하고,<br>
>ALLATORIxDEMO 이 함수만 존재하는 경우가 있다.<br>
><br>

```xml
// 내용을 확인해 보니.

android.applicationVariants.all{ variant -> 
    if(variant.getName().toLowerCase(Locale.getDefault()).endsWith("release")){
        println("release start allatori start");
        runAllatori(variant) // 난독화==> 여기에 예외처리 되어있지 않으면 난독화 처리가 되버린다.

    }else{
        println("debug start allatori start");

    }
}

// Debug로 build시 'debug start allatori start'
// Release로 build시 'release start allatori start'

// allatori가 Demo일 경우
// DEMO VERSION!, NOT FOR COMMERCIAL USE! 라고 뜰 것이다. 
// allatori는 해외 솔루션이다.

```
<br>

>난독화 예외처리방법은 allatori.xml파일을 찾는다.<br>
>(단, allatori.xml은 build.gradle의 난독화 부분에 정의된 파일이다.)<br>
>참고 : http://www.allatori.com/doc.html#keep-names-access <br>

```xml
<config>
 <keep-names>
  ...
  <class template="class com.hi.smart.BaseActivity">
    <field access="private+"/><method templete="private+ *(**)"/>
  </class>
  ...
 </keep-names>
</config>

// 1. 중간에 class template처럼 정의하면 해당 Class는 난독화 제외된다.
// 2. 난독화를 제외하기엔 너무 크고 중요한 class라면 class를 난독화제외 부분만 쪼개서 위에처럼 정의하면 된다.
// 3. 혹은, 대상 클래스가 난독화예외처리가 안되면 2와 같은 방법을 사용한다.

// 정의의 자세한 내용은 위의 사이트 링크를 참고한다.
// 간단히 말하면 private는 private만, private+는 private과 wired access(그놈을 접근하는 넘들)까지
//              난독화 대상에서 제외함을 의미한다.

// release로 Build시 allatori DEMO라 뜨는데, 이건
// 라이센스 적용이 필요한 부분인지 체크가 필요하다.

```

> 라이센스 관련

```xml

라이센스는 1년마다 갱신하는게 원칙이며,
allatori.jar를 1년마다 교체하면 된다.

해당 jar는 AndroidProject의 lib하위에 넣거나,
내부적으로 관리하는 원격저장소(NexusRepo 같은)에 보관하고,

build.gradle에서 끌어오도록 스크립트를 수정한다.
(implementation)

```

<p>

## 50008 에러 (우회Session)
> 기본적인 이중화 서버에서 발생하는 문제.<br>
> 만약 톰캣을 사용하고 있고, XAS가 1/2번 서버에 올라가있으면 두 서버의 `세션 클러스터링` 정보 확인이 필요하다.<br>
> ==>AppShield는 따로 톰캣 클러스터링 설정이 필요없으며, 대신<br>
> 두 서버의 trunc 값을 일치시켜야 한다.<br>
> 새벽 1시를 기점으로 두 trunc값이 변경되는데, 가끔 서로 다른 값으로 설정되는 문제가 있다.<br>
> 이럴경우 두 숫자를 다시 `2` 혹은 `1`로 맞춰야 한다.<br>



<p>