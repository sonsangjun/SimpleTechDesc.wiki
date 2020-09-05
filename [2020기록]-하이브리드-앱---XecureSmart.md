# 환경
>tomcat9, springFramework, linux(3.10.0-1062.4.1.el7.x86_64)  
>android Studio, gradle-6.0.1

# 참고URL
|설명|주소|
|----|----|
|WebView 초기설정 | https://thdev.tech/androiddev/2016/08/11/Android-WebView-JavascriptInterface-Example/ |
|Context | https://shinjekim.github.io/android/2019/11/01/Android-context%EB%9E%80/ |
|Permission| https://s262701-id.tistory.com/96 |
|Activity결과받기|http://zeany.net/54|
|공개,비공키이해|https://vitalholic.tistory.com/368|
|XecureSmart - eGov|https://www.egovframe.go.kr/wiki/doku.php?id=egovframework:hyb3.6:guide:add:npki_xecuresmart|
|인증서위치 | https://mainia.tistory.com/3087 |
|@JavascriptInterface 관련 | https://j-a-l.tistory.com/83 | 

# 참고내용
## JavascriptInterface 사용

```xml
1. activity의 onCreate에서 WebView 객체 생성
   (웹뷰 객체는 해당Activity에서 사용하는 것)

1.1. WebView에서 getSetting()호출하여 WebSetting객체 가져오기
     그리고나서 이것저것 세팅하기.
     
     webSetting.setDefaultTextEncodingName("UTF-8"); // 이건 개발하는 앱마다 다름.
     webSetting.setJavaScriptEnabled(true); // javascriptInterface로 호출할 것 있으니 true가 맞다. 하지만, XSS같은 보안이슈가 있는 것 같다.
     webSetting.setBiltInZoomControls(true); // 안드로이드에서 제공하는 줌 아이콘 사용 (이건선택옵션)

2. webView에 addJavascriptInterface 설정하기
   
   webView.addJavascriptInterface( JavaClass인스턴스 객체, "자바스크립트에서 사용할 객체명");
   
   ex) // (getCurrentWebView는 임의 정의 함수, WebView가져오는건 개발자마다 다름)
       WebView view = getCurrentWebView(); 
   
       // new로 가져오는 사람은 그렇게 가져와도 된다. 여기서는 객체 한개만 필요해서 getInstance를 정의하여 호출
       TestClass testClass = TestClass().getInstance(); 

       // Java와 Javascript에서 사용할 객체명을 입력
       view.addJavascriptInterface(testClass, "webTestClass");

3. 정의후 웹뷰에서 호출시 Java함수를 호출할 수 있다.
   Javascript객체는 window객체 하위에 존재한다. (버젼에 따라 document 하위에 존재하기도 하는 모양.)

   ex) webTestClass.testMethod(); // testMethod는 Java에 정의한 함수명 window객체명은 생략해서 사용해도 된다.
   ex) window.webTestClass.testMethod(); // 이렇게 호출해도 된다.

```

## 액티비티 결과 데이터 받기

> 위에 링크를 걸어놓았지만, 시간이 지난 후 내가 봤을 때 어느정도 감을 찾을 수 있게끔 정리해놓는다.

```xml

1. Activity로부터 결과받으려면 startActivity가 아닌 startActivityForResult 사용할 것.

2. 새로 생성된 Activity에서 자신을 호출한 Activity에게 값 넘기려면 setResult에 세팅할 것.

3. 그러면 모Activity의 onActivityResult 메소드가 호출되며 그 놈이 값을 받음(콜백느낌)

```

## 공인인증서 CN등등 가져오기

> 내용전부를 공개하면 `혼나니까` 일부만 적음.<br>
> 인증서는 SignDataCMS -> SignDataCMSWithSerial을 호출하여<br>
> 인증서 선택 액티비티를 띄움니다. (showCertSelectWindow) <br>
> <br>
> 만약 인증서 정보를 액티비티가 아니라 직접 웹브라우저에 파싱하려면<br>
> CertMgr객체를 getInstance함수로 가져와 getCertTree함수로 인증서 목록을 가져온다.<br>
> 이걸 좀더 보기좋게 고치려면 XDetailDataParser.parse를 호출하여 고친다.<br>
> 해당내용은 예제샘플에 있으니 함수/클래스 명으로 잘 찾아보길.<br>
> (aCertMgr.getCertTree 로 검색하여 역으로 올라가면 대충 느낌이 온다.)<br>
> <br>
> `가져올때, permission은 꼭 허가`해주라. 안하면 못가져온다.

## 전자서명 및 VID메시지

> 쿠키를 먹을 수 있는 <br>
> 예민한 내용이라서 코드 전부를 적을 수는 없고, 그 지점만 기술한다.<br>

```xml
// SignedMsg만 진행시.
XecureSmart.java 참고.
==> signedMsg : SignEnvelopMgr.signedDataCMS 호출

// signedMsg 및 Vid메시지까지 가져오려면
XecureSmart.java 참고
==> signedMsg : SignEnvelopMgr.signDataCMS 호출
==> vidMsg : SignEnvelopMgr.envelopIdNum 호출 (후, getVidInfo()함수 호출해서 가져와야 함.)

* 두 함수 파라메터 중...
  aXaddr이 Ip나 도메인같은 Url이 들어가는데,
  현재는 사용하지 않는 값으로 보인다.

* 여기서 VID메시지는 공인인증서내 주민번호 해시값을 의미한다. (여기까지만!)


만약, 액티비티나 보안키패드를 사용하지 않는다면,
'나는 네이티브가 아니라 웹뷰의 클라이언트에서 다 할거다!!'
라면...해당 함수호출 부분만 보면 된다.

물론, 그 함수는 JavascriptInterface를 사용하지 않으므로 그 함수를 한번 감싸서 
@JavascriptInterface를 붙여 웹뷰에서 호출해야겠지.


함수호출부분 위에 존재하는 코드는 다 그런 부수적인 역할을 하는 코드이다.

파라메터는 전부 사용하는지는 모르겠지만, 전부 값은 넣어주는게 확실하다.
(이 부분은 샘플을 참고하며 진행할 것.)

```

<p>

# 문제내용
## gradle을 외부망에서 받을 수 없음.

> 인터넷에 많은 해결책이 있다. 그걸 참고하도록  
> 또는, `[2020기록] 안드로이드 스튜디오(Android Studio)` 참고

```xml
간단히 설명하면

1. https://services.gradle.org/distributions/ 에서 그래들Zip 파일 받기.
2. 안드로이드 스튜디오 프로젝트의 gradle-wrapper.properties 수정하기
   distributionUrl이 외부망으로 적혀있는데,

   distributionUrl=file:/C:/...프로젝트 경로.../gradle/wrapper/dists/gradle-6.0.1-all.zip

   (받은 파일이 gradle-6.0.1-all.zip 이라 가정한 경로.)
   (인터넷에서 받은 파일은 '프로젝트/gradle/wrapper/dists/ 경로에 넣어주세요.)
   (아마, dists 폴더가 없을 수 있습니다. 생성후 대상 파일을 넣어주세요.)

```

## ERROR: Module 'app': platform 'android-28' not found. and Design editor is unavailable until after a successful project sync

> 안드로이드 SDK가 올바르게 설치되었는지 확인한다.  

참고<br>

`https://stackoverflow.com/questions/60681045/error-module-app-platform-android-28-not-found-and-design-editor-is-unava`

```xml

* 만약, 외부망이 붙지 않는다면.
  공통팀에 문의하기 바람.

```

## ERROR: Cause: unable to find valid certification path to requested target

> 회사망에서 개발하는 경우.  
> 간혹 외부망을 붙을 때 인증서 문제가 발생하여 HTTPS 연결이 불가능 할 수 있다.  

gradle의 repositories의 jcenter() 나 google()은<br>
기본적으로 Https 연결을 사용한다.<br>
그런데 그게 회사망을 통하면 연결이 안되는 경우가 있다.<br>

그냥, 이거는 회사망에서 개발하지 않는게 좋다.<br>
회사망에서 개발하려면 인프라 담당자와 협의해서 해결해야할 것 같은데<br>

쉽게 될지 모르겠다.
(아니면 휴대폰USB로 인터넷 붙어서 작업하는 방법이 있다.)


## Could not find com.android.tools.build:gradle:3.6.2.

> 위 메시지는 많은 오류메시지 중 하나이고.  
> 실제 오류 URL을 입력하면 파일이 있는 경우가 있다.  
> 그냥, repositories에 jcenter(), google() 말고 maven경로를 하나 더 추가한다.  

```xml

buildscript {
    repositories {
        maven { url 'https://dl.google.com/dl/android/maven2' } //==> 요놈 추가
        jcenter{ url "https://jcenter.bintray.com/"}
        google{ url "https://google.com/"}
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.6.2'

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

```

## Failed to resolve: com.android.support:appcompat-v7:28.1.0
> 참고 : https://stackoverflow.com/questions/51962088/android-failed-to-resolve-com-android-supportappcompat-v728-1-1

> 이런류의 오류는 인터넷 검색이 제일 확실하다.  
> 바리에이션이 너무 많기 때문에 여기에 일일 다 적을 수 없다.

```xml

dependencies {
    // +는 원래 쓰면 안되지만, 일단 테스트를 위해 사용
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.android.support:appcompat-v7:28.0.0-rc01' // ==> 요놈
}

```

## 안드로이드(이클립스) NoClassdeffoundError

아래주소 참고(이클립스IDE라서 따로정리안함)
<p>
https://88oy.tistory.com/261

<p>

## 공인인증서를 못 가져오는 경우

> JavascriptInterface를 통해 인증서 목록을 화면으로 불러오려고 하는데<br>
> 샘플을 기준으로 적용중에 발생한 문제라면<br>
> 아래참고

```xml
1. 우선, 파일에 접근할 수 있는 permission이 존재하는지 확인. 
   퍼미션이 없으면 파일(공인인증파일포함)에 접근할 수 없다.
   인증서목록 가져오는 함수가 JNI를 통한 Native 함수라서 안드로이드에 Exception를 던지지 않고 혼자 오류나고 끝나버린다.
   (이건 추정, 아마 내부적으로 permission denied가 발생했겠지.)

   이런경우, 개발자는 왜 에러가 발생했는지 알 수 없다.

   코드를 똑같이 옮겼음에도 발생한다면 우선 이걸 의심해라.

2. 파일접근 관련 Permission이 AndroidManifest.xml에 등록되어 있는지 확인한다.
   Activity onCreate에서 권한을 확인했더라도 애초에 매니패스트에 등록되어있지 않으면 의미가없다.

   제공된 샘플 JavaCode에서 검사하는 Permission은 WRITE_EXTERNAL_STORAGE 이다. 
```

위 두개만 확인하면 웬만하면 공인인증서 목록을 읽을 수 있다.

## ...Fatal signal 11 (SISEGV), code 1 (SEGV_MAPERR), fault addr 0x0 in tid 19279 ... (JavaBridge), pid 19152 (...

> @JavascriptInterface으로 구현한 메소드를 클라이언트에서 호출할 시, <br>
> 나타나는 에러내용.<br>

코드를 맞게 전부 다 옮겼음에도 호출 시 에러가 나타난다.<br>
permission문제인가 싶어 확인했지만, 권한이 있음에도 에러가 발생한다.<br>

```xml
// 원인이 조금 어처구니 없었다.
에러내용으로 so파일이나 jni가 튀어나와서 그 부분만 자꾸 살폈는데

config파일중 

preference.cfg

파일이 누락되어 생긴 문제다.
파일 내용엔 그냥 version내용밖에 없는 것 같은데... 이게 머시 중한디... 에휴.
해당파일의 경로를 /assets/res/ 에 두어야 한다.

해당 파일을 다른 경로에 넣어 다시 실행해보니, 역시 메모리 문제라며 죽는다.

모르겠다. libXecureCrypto.so에서 참고하는게 있나보지 뭐...
```

## 공인인증서 패스워드 변경등등 인증서 암호관련 오류

> 1. 인증서 암호를 바꿨는데 안 바뀐다던가(앱 실행 후, 최초 한 번 시도시 변경 안될때) <br>
> 2. 올바른 인증서 암호를 입력했는데, 자꾸 틀렸다고 오류가 발생한다거나. <br>

```xml

XecureSmart.java 파일을 탐색하던 중.
이런 주석 문구가 있었다.

// 인증서 암호를 String으로 넘겨주면 '가비지 컬렉터'가 동작하기 전 까지 메모리 남아있어 문제가 된다.
// 트랜스키 사용 시 결과값으로 받은 byte[]를 넘겨주어 전자서명을 실행하고 사용한 byte[]는 리셋하기.

// 그리고, 바로

XUtil.resetByteArray(aPassword, aRandomValue);

// 가 호출되었다.
// 그냥 'resetByteArray'함수만 Java코드에서 검색하니.
// 생각보다 많이 나왔다. 특히, finish()에서 호출하는 비중이 의외로 있다.
// (암호 변경 activity에도 있더라. sample코드 받아서 작업 중인 분들은 그거 참고할 것.)

```

처음엔 JavascriptInterface를 뚫어서 생기는 문제로 판단했는데, <br>
주석내용으로 추정해볼때, 솔루션 개발자들이 이미 겪었고, 나름 해결 방안을 찾은걸로 보인다. <br>

해당내용은 아직 해결 진행 중이다... 테스트 후 결과 볼 예정 <br>


==> 의미없다.
인증서 암호 변경부분은 결국 Native Method 영역이고, 안에서 Exception이 발생했음에도 result 0을 반환할 수 있어서<br>
그냥, 최초 한 번정도 생기는 문제기도 하고, 안바뀌면 두 번 호출하도록 해야겠다.

<p>

## (해결중) 암호화 비밀번호를 통한 공인인증서 비밀번호 유효성 체크
> 동일한 randomKey, 동일한 암호데이터, 동일한 subjectRDN을 집어넣었는데... 안되네?<br>

CertMgr의 verifyPassword 함수를 체크중.

## 추가중...