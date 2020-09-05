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
|JNI의 NewStringUTF | https://rerethink.tistory.com/entry/jni%EB%AC%B8%EC%9E%90%EC%97%B4-%EC%A0%84%EB%8B%AC-%EC%9D%B8%EC%9E%90 |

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

```xml
// Lib 버젼비교.
//샘플
2020-09-05 12:39:05.152 22861-22861/[] D/KeyCryptM: 버전 : 1.1.2.4+20200226132239
2020-09-05 12:39:05.154 22861-22861/[] D/KeyCryptM: 강제 체크 Test : 0
2020-09-05 12:39:05.155 22861-22861/[] D/KeyCryptM: 강제 체크 Test : -1
2020-09-05 12:39:05.157 22861-22861/[] D/KeyCryptM: 강제 체크 : decPw : password1!

// POC
2020-09-05 12:40:07.617 24034-24034/[] D/KeyCryptM: 버전 : 1.1.2.4+20200226132239
2020-09-05 12:40:07.619 24034-24034/[] D/KeyCryptM: 강제 체크 Test : -1
2020-09-05 12:40:07.621 24034-24034/[] D/KeyCryptM: 강제 체크 Test : -1


```


#### 2020.09.05, XUtil을 통해 Password 복호화를 시도했다.

```xml
// 2020.09.05, XUtil을 통해 Password 복호화를 시도했다.
// Sample은 되고, 내가 poc중인 App이 안되는 이유가 설마 Charset이 달라서 인가...?
// 실제로 샘플에서 복호화 시도 결과... 된다.
// 2020-09-05 12:11:28.695 19685-19685/com.softforum.sample D/KeyCryptM: 강제 체크 : decPw : password1!
// 아놔!! 그러면, 샘플코드를 처음부터 차근차근 봐야겠네. 

2020-09-05 12:03:10.910 17587-17587/[Package경로가림]: java_vm_ext.cc:570] JNI DETECTED ERROR IN APPLICATION: input is not valid Modified UTF-8: illegal start byte 0x91
2020-09-05 12:03:10.910 17587-17587/[Package경로가림]: java_vm_ext.cc:570]     string: 'Җr��Z(_�=�����'
2020-09-05 12:03:10.910 17587-17587/[Package경로가림]: java_vm_ext.cc:570]     input: '0xd2 0x96 0x72 <0x91> 0x96 0x5a 0x28 0x5f 0xeb 0x3d 0x92 0xeb 0xf4 0xfe 0x88 0x12'
2020-09-05 12:03:10.910 17587-17587/[Package경로가림]: java_vm_ext.cc:570]     in call to NewStringUTF
2020-09-05 12:03:10.910 17587-17587/[Package경로가림]: java_vm_ext.cc:570]     from java.lang.String com.softforum.xecure.core.CoreWrapper.decryptPassword(java.lang.String, byte[])
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642] Runtime aborting...
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642] Dumping all threads without mutator lock held
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642] All threads:
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642] DALVIK THREADS (38):
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642] "main" prio=10 tid=1 Runnable
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=0 dsCount=0 flags=0 obj=0x71fa5928 self=0x73b7106000
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17587 nice=-10 cgrp=default sched=0/0 handle=0x73b866dee8
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   | state=R schedstat=( 2025292758 288855383 1670 ) utm=174 stm=28 core=4 HZ=100
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7ffdefe000-0x7ffdf00000 stackSize=8192KB
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes= "abort lock" "mutator lock"(shared held)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 0000000000413b34  /apex/com.android.runtime/lib64/libart.so (art::DumpNativeStack(std::__1::basic_ostream<char, std::__1::char_traits<char>>&, int, BacktraceMap*, char const*, art::ArtMethod*, void*, bool)+140)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 00000000004fb218  /apex/com.android.runtime/lib64/libart.so (art::Thread::DumpStack(std::__1::basic_ostream<char, std::__1::char_traits<char>>&, bool, BacktraceMap*, bool) const+504)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 000000000051562c  /apex/com.android.runtime/lib64/libart.so (art::DumpCheckpoint::Run(art::Thread*)+820)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 000000000050e998  /apex/com.android.runtime/lib64/libart.so (art::ThreadList::RunCheckpoint(art::Closure*, art::Closure*)+528)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 000000000050dd58  /apex/com.android.runtime/lib64/libart.so (art::ThreadList::Dump(std::__1::basic_ostream<char, std::__1::char_traits<char>>&, bool)+1792)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 00000000004bad98  /apex/com.android.runtime/lib64/libart.so (art::Runtime::Abort(char const*)+1352)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #06 pc 000000000000c650  /system/lib64/libbase.so (android::base::LogMessage::~LogMessage()+608)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #07 pc 0000000000379394  /apex/com.android.runtime/lib64/libart.so (art::JavaVMExt::JniAbort(char const*, char const*)+1604)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #08 pc 0000000000379554  /apex/com.android.runtime/lib64/libart.so (art::JavaVMExt::JniAbortV(char const*, char const*, std::__va_list)+108)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #09 pc 000000000036b918  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::ScopedCheck::AbortF(char const*, ...)+136)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #10 pc 000000000036b808  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::ScopedCheck::CheckNonHeapValue(char, art::(anonymous namespace)::JniValueType)+1176)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #11 pc 0000000000369fc8  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::ScopedCheck::CheckPossibleHeapValue(art::ScopedObjectAccess&, char, art::(anonymous namespace)::JniValueType)+192)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #12 pc 0000000000369750  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::ScopedCheck::Check(art::ScopedObjectAccess&, bool, char const*, art::(anonymous namespace)::JniValueType*)+624)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #13 pc 000000000035f4b0  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::CheckJNI::NewStringUTF(_JNIEnv*, char const*)+672)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #14 pc 00000000000bc1fc  /data/app/[Package경로가림]-SZjgxrcTZRFFJpwOgkpc7g==/lib/arm64/libXWClientSM_jni.so (Java_com_softforum_xecure_core_CoreWrapper_decryptPassword+148)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #15 pc 0000000000140350  /apex/com.android.runtime/lib64/libart.so (art_quick_generic_jni_trampoline+144)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #16 pc 00000000001375b8  /apex/com.android.runtime/lib64/libart.so (art_quick_invoke_static_stub+568)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #17 pc 00000000001460cc  /apex/com.android.runtime/lib64/libart.so (art::ArtMethod::Invoke(art::Thread*, unsigned int*, unsigned int, art::JValue*, char const*)+276)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #18 pc 00000000002e3d38  /apex/com.android.runtime/lib64/libart.so (art::interpreter::ArtInterpreterToCompiledCodeBridge(art::Thread*, art::ArtMethod*, art::ShadowFrame*, unsigned short, art::JValue*)+384)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #19 pc 00000000002dedc4  /apex/com.android.runtime/lib64/libart.so (bool art::interpreter::DoCall<false, false>(art::ArtMethod*, art::Thread*, art::ShadowFrame&, art::Instruction const*, unsigned short, art::JValue*)+900)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #20 pc 00000000005a5538  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+368)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #21 pc 0000000000131994  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_static+20)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #22 pc 000000000012d956  [anon:dalvik-classes.dex extracted in memory from /data/app/[Package경로가림]-SZjgxrcTZRFFJpwOgkpc7g==/base.apk] (com.softforum.xecure.util.XUtil.decryptPassword+2)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #23 pc 00000000005a5838  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+1136)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #24 pc 0000000000131994  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_static+20)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #25 pc 0000000000131fe4  [anon:dalvik-classes.dex extracted in memory from /data/app/[Package경로가림]-SZjgxrcTZRFFJpwOgkpc7g==/base.apk] ([Package경로가림].newKeypadActivity$2.onClick+524)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #26 pc 00000000005a4494  /apex/com.android.runtime/lib64/libart.so (MterpInvokeInterface+1740)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #27 pc 0000000000131a14  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_interface+20)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #28 pc 00000000002e92c2  /system/framework/framework.jar (android.view.View.performClick+74)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #29 pc 00000000005a3948  /apex/com.android.runtime/lib64/libart.so (MterpInvokeSuper+2312)
2020-09-05 12:03:11.142 17587-17587/[Package경로가림]: runtime.cc:642]   native: #30 pc 0000000000131894  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_super+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #31 pc 000000000040a51c  /system/framework/framework.jar (android.widget.TextView.performClick)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #32 pc 00000000005a2ca8  /apex/com.android.runtime/lib64/libart.so (MterpInvokeVirtual+1432)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #33 pc 0000000000131814  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_virtual+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #34 pc 00000000002e92f6  /system/framework/framework.jar (android.view.View.performClickInternal+6)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #35 pc 00000000005a5030  /apex/com.android.runtime/lib64/libart.so (MterpInvokeDirect+1168)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #36 pc 0000000000131914  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_direct+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #37 pc 00000000002e4814  /system/framework/framework.jar (android.view.View.access$3600)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #38 pc 00000000005a5838  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+1136)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #39 pc 0000000000131994  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_static+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #40 pc 00000000002be56c  /system/framework/framework.jar (android.view.View$PerformClick.run+16)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #41 pc 00000000005a4494  /apex/com.android.runtime/lib64/libart.so (MterpInvokeInterface+1740)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #42 pc 0000000000131a14  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_interface+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #43 pc 00000000003558b8  /system/framework/framework.jar (android.os.Handler.handleCallback+4)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #44 pc 00000000005a5838  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+1136)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #45 pc 0000000000131994  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_static+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #46 pc 0000000000355724  /system/framework/framework.jar (android.os.Handler.dispatchMessage+8)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #47 pc 00000000005a2ca8  /apex/com.android.runtime/lib64/libart.so (MterpInvokeVirtual+1432)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #48 pc 0000000000131814  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_virtual+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #49 pc 0000000000395dea  /system/framework/framework.jar (android.os.Looper.loop+466)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #50 pc 00000000005a5838  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+1136)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #51 pc 0000000000131994  /apex/com.android.runtime/lib64/libart.so (mterp_op_invoke_static+20)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #52 pc 00000000001a6400  /system/framework/framework.jar (android.app.ActivityThread.main+208)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #53 pc 00000000002b4668  /apex/com.android.runtime/lib64/libart.so (_ZN3art11interpreterL7ExecuteEPNS_6ThreadERKNS_20CodeItemDataAccessorERNS_11ShadowFrameENS_6JValueEbb.llvm.16017486636107417700+240)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #54 pc 0000000000593e30  /apex/com.android.runtime/lib64/libart.so (artQuickToInterpreterBridge+1024)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #55 pc 0000000000140468  /apex/com.android.runtime/lib64/libart.so (art_quick_to_interpreter_bridge+88)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #56 pc 00000000001375b8  /apex/com.android.runtime/lib64/libart.so (art_quick_invoke_static_stub+568)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #57 pc 00000000001460cc  /apex/com.android.runtime/lib64/libart.so (art::ArtMethod::Invoke(art::Thread*, unsigned int*, unsigned int, art::JValue*, char const*)+276)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #58 pc 00000000004b2c20  /apex/com.android.runtime/lib64/libart.so (art::(anonymous namespace)::InvokeWithArgArray(art::ScopedObjectAccessAlreadyRunnable const&, art::ArtMethod*, art::(anonymous namespace)::ArgArray*, art::JValue*, char const*)+104)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #59 pc 00000000004b4668  /apex/com.android.runtime/lib64/libart.so (art::InvokeMethod(art::ScopedObjectAccessAlreadyRunnable const&, _jobject*, _jobject*, _jobject*, unsigned long)+1472)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #60 pc 000000000043fdb0  /apex/com.android.runtime/lib64/libart.so (art::Method_invoke(_JNIEnv*, _jobject*, _jobject*, _jobjectArray*)+48)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at com.softforum.xecure.core.CoreWrapper.decryptPassword(Native method)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at com.softforum.xecure.util.XUtil.decryptPassword(XUtil.java:533)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at [Package경로가림].newKeypadActivity$2.onClick(newKeypadActivity.java:186)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.view.View.performClick(View.java:7869)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.widget.TextView.performClick(TextView.java:14958)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.view.View.performClickInternal(View.java:7838)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.view.View.access$3600(View.java:886)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.view.View$PerformClick.run(View.java:29362)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.os.Handler.handleCallback(Handler.java:883)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.os.Handler.dispatchMessage(Handler.java:100)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.os.Looper.loop(Looper.java:237)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at android.app.ActivityThread.main(ActivityThread.java:8125)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.reflect.Method.invoke(Native method)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:496)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:1100)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] "Jit thread pool worker thread 0" prio=10 tid=2 Native
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640318 self=0x7323e0e000
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17593 nice=-20 cgrp=default sched=0/0 handle=0x732514bd40
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 698878872 17288806 641 ) utm=55 stm=14 core=2 HZ=100
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x732504d000-0x732504f000 stackSize=1023KB
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17593/stack)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 000000000008033c  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+28)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000014c094  /apex/com.android.runtime/lib64/libart.so (art::ConditionVariable::WaitHoldingLocks(art::Thread*)+148)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 00000000005170bc  /apex/com.android.runtime/lib64/libart.so (art::ThreadPool::GetTask(art::Thread*)+260)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000000516430  /apex/com.android.runtime/lib64/libart.so (art::ThreadPoolWorker::Run()+144)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 0000000000515ee4  /apex/com.android.runtime/lib64/libart.so (art::ThreadPoolWorker::Callback(void*)+148)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 00000000000e3b24  /apex/com.android.runtime/lib64/bionic/libc.so (__pthread_start(void*)+36)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #06 pc 0000000000085330  /apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   (no managed stack frames)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] "Signal Catcher" prio=10 tid=7 WaitingInMainSignalCatcherLoop
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640390 self=0x7328520000
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17598 nice=-20 cgrp=default sched=0/0 handle=0x7325046d50
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 342539 8230 8 ) utm=0 stm=0 core=6 HZ=100
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324f50000-0x7324f52000 stackSize=991KB
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17598/stack)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 00000000000cf0e8  /apex/com.android.runtime/lib64/bionic/libc.so (__rt_sigtimedwait+8)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 00000000000905b4  /apex/com.android.runtime/lib64/bionic/libc.so (sigwait+68)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 00000000004dd27c  /apex/com.android.runtime/lib64/libart.so (art::SignalCatcher::WaitForSignal(art::Thread*, art::SignalSet&)+420)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 00000000004dbba4  /apex/com.android.runtime/lib64/libart.so (art::SignalCatcher::Run(void*)+292)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 00000000000e3b24  /apex/com.android.runtime/lib64/bionic/libc.so (__pthread_start(void*)+36)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 0000000000085330  /apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   (no managed stack frames)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] "ADB-JDWP Connection Control Thread" prio=10 tid=8 WaitingInMainDebuggerLoop
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640408 self=0x7319c06400
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17599 nice=-20 cgrp=default sched=0/0 handle=0x7324f40d50
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 1734612 248616 13 ) utm=0 stm=0 core=7 HZ=100
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324e4a000-0x7324e4c000 stackSize=991KB
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17599/stack)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 00000000000cefe8  /apex/com.android.runtime/lib64/bionic/libc.so (__ppoll+8)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000008dea0  /apex/com.android.runtime/lib64/bionic/libc.so (poll+88)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 0000000000008c98  /apex/com.android.runtime/lib64/libadbconnection.so (adbconnection::AdbConnectionState::RunPollLoop(art::Thread*)+816)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000000007094  /apex/com.android.runtime/lib64/libadbconnection.so (adbconnection::CallbackFunction(void*)+1076)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 00000000000e3b24  /apex/com.android.runtime/lib64/bionic/libc.so (__pthread_start(void*)+36)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 0000000000085330  /apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   (no managed stack frames)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642] "HeapTaskDaemon" prio=10 tid=9 WaitingForTaskProcessor
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a6420d8 self=0x73b7109800
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17600 nice=4 cgrp=default sched=0/0 handle=0x7324e3ad50
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 48308500 3319770 24 ) utm=3 stm=1 core=4 HZ=100
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324d38000-0x7324d3a000 stackSize=1039KB
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17600/stack)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 000000000008033c  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+28)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000014c094  /apex/com.android.runtime/lib64/libart.so (art::ConditionVariable::WaitHoldingLocks(art::Thread*)+148)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 000000000028fe5c  /apex/com.android.runtime/lib64/libart.so (art::gc::TaskProcessor::GetTask(art::Thread*)+508)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 00000000002906dc  /apex/com.android.runtime/lib64/libart.so (art::gc::TaskProcessor::RunAllTasks(art::Thread*)+92)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at dalvik.system.VMRuntime.runHeapTasks(Native method)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$HeapTaskDaemon.runInternal(Daemons.java:523)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$Daemon.run(Daemons.java:137)
2020-09-05 12:03:11.143 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.run(Thread.java:919)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] "ReferenceQueueDaemon" prio=10 tid=10 Waiting
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640480 self=0x73b710b400
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17601 nice=4 cgrp=default sched=0/0 handle=0x7324d28d50
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 15152654 3404460 17 ) utm=1 stm=0 core=1 HZ=100
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324c26000-0x7324c28000 stackSize=1039KB
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17601/stack)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 000000000008033c  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+28)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000014c094  /apex/com.android.runtime/lib64/libart.so (art::ConditionVariable::WaitHoldingLocks(art::Thread*)+148)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 000000000040ef44  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, long, int, bool, art::ThreadState)+620)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 00000000004109d0  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, art::ObjPtr<art::mirror::Object>, long, int, bool, art::ThreadState)+288)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Native method)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - waiting on <0x0f1d3904> (a java.lang.Class<java.lang.ref.ReferenceQueue>)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Object.java:442)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Object.java:568)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$ReferenceQueueDaemon.runInternal(Daemons.java:215)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - locked <0x0f1d3904> (a java.lang.Class<java.lang.ref.ReferenceQueue>)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$Daemon.run(Daemons.java:137)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.run(Thread.java:919)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] "FinalizerDaemon" prio=10 tid=11 Waiting
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a6404f8 self=0x73b71a2000
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17602 nice=4 cgrp=default sched=0/0 handle=0x7324c16d50
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 5118233 385500 14 ) utm=0 stm=0 core=0 HZ=100
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324b14000-0x7324b16000 stackSize=1039KB
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17602/stack)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 000000000008033c  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+28)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000014c094  /apex/com.android.runtime/lib64/libart.so (art::ConditionVariable::WaitHoldingLocks(art::Thread*)+148)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 000000000040ef44  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, long, int, bool, art::ThreadState)+620)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 00000000004109d0  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, art::ObjPtr<art::mirror::Object>, long, int, bool, art::ThreadState)+288)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Native method)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - waiting on <0x03e8aeed> (a java.lang.Object)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Object.java:442)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:190)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - locked <0x03e8aeed> (a java.lang.Object)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:211)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$FinalizerDaemon.runInternal(Daemons.java:271)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$Daemon.run(Daemons.java:137)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.run(Thread.java:919)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] "FinalizerWatchdogDaemon" prio=10 tid=12 Sleeping
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640570 self=0x73b71a3c00
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17603 nice=4 cgrp=default sched=0/0 handle=0x7324b04d50
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 370692 1814692 5 ) utm=0 stm=0 core=1 HZ=100
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7324a02000-0x7324a04000 stackSize=1039KB
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17603/stack)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 0000000000080340  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+32)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000014c4d0  /apex/com.android.runtime/lib64/libart.so (art::ConditionVariable::TimedWait(art::Thread*, long, int)+168)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 000000000040ef58  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, long, int, bool, art::ThreadState)+640)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 00000000004109d0  /apex/com.android.runtime/lib64/libart.so (art::Monitor::Wait(art::Thread*, art::ObjPtr<art::mirror::Object>, long, int, bool, art::ThreadState)+288)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.sleep(Native method)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - sleeping on <0x07ace122> (a java.lang.Object)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.sleep(Thread.java:440)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   - locked <0x07ace122> (a java.lang.Object)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.sleep(Thread.java:356)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$FinalizerWatchdogDaemon.sleepForMillis(Daemons.java:383)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$FinalizerWatchdogDaemon.waitForFinalization(Daemons.java:411)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$FinalizerWatchdogDaemon.runInternal(Daemons.java:323)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Daemons$Daemon.run(Daemons.java:137)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Thread.run(Thread.java:919)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] "Binder:17587_1" prio=10 tid=13 Native
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a6405e8 self=0x73285d8800
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17604 nice=0 cgrp=default sched=0/0 handle=0x73248f4d50
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 12786463 15551613 52 ) utm=1 stm=0 core=4 HZ=100
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x73247fe000-0x7324800000 stackSize=991KB
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17604/stack)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 00000000000cefa4  /apex/com.android.runtime/lib64/bionic/libc.so (__ioctl+4)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000008bde4  /apex/com.android.runtime/lib64/bionic/libc.so (ioctl+132)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 00000000000588f4  /system/lib64/libbinder.so (android::IPCThreadState::talkWithDriver(bool)+260)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000000058ad0  /system/lib64/libbinder.so (android::IPCThreadState::getAndExecuteCommand()+24)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 000000000005929c  /system/lib64/libbinder.so (android::IPCThreadState::joinThreadPool(bool)+60)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 000000000007f918  /system/lib64/libbinder.so (android::PoolThread::threadLoop()+24)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #06 pc 00000000000137a4  /system/lib64/libutils.so (android::Thread::_threadLoop(void*)+284)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #07 pc 00000000000f1854  /system/lib64/libandroid_runtime.so (android::AndroidRuntime::javaThreadShell(void*)+140)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #08 pc 00000000000e3b24  /apex/com.android.runtime/lib64/bionic/libc.so (__pthread_start(void*)+36)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #09 pc 0000000000085330  /apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   (no managed stack frames)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642] "Binder:17587_2" prio=10 tid=14 Native
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | group="" sCount=1 dsCount=0 flags=1 obj=0x1a640660 self=0x7319cf3c00
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17605 nice=0 cgrp=default sched=0/0 handle=0x73247ecd50
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 31099540 16352385 66 ) utm=2 stm=0 core=4 HZ=100
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x73246f6000-0x73246f8000 stackSize=991KB
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17605/stack)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 00000000000cefa4  /apex/com.android.runtime/lib64/bionic/libc.so (__ioctl+4)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #01 pc 000000000008bde4  /apex/com.android.runtime/lib64/bionic/libc.so (ioctl+132)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 00000000000588f4  /system/lib64/libbinder.so (android::IPCThreadState::talkWithDriver(bool)+260)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000000058ad0  /system/lib64/libbinder.so (android::IPCThreadState::getAndExecuteCommand()+24)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 000000000005929c  /system/lib64/libbinder.so (android::IPCThreadState::joinThreadPool(bool)+60)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 000000000007f918  /system/lib64/libbinder.so (android::PoolThread::threadLoop()+24)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #06 pc 00000000000137a4  /system/lib64/libutils.so (android::Thread::_threadLoop(void*)+284)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #07 pc 00000000000f1854  /system/lib64/libandroid_runtime.so (android::AndroidRuntime::javaThreadShell(void*)+140)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #08 pc 00000000000e3b24  /apex/com.android.runtime/lib64/bionic/libc.so (__pthread_start(void*)+36)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #09 pc 0000000000085330  /apex/com.android.runtime/lib64/bionic/libc.so (__start_thread+64)
2020-09-05 12:03:11.144 17587-17587/[Package경로가림]: runtime.cc:642]   native: #04 pc 000000000005929c  /system/lib64/libbinder.so (android::IPCThreadState::joinThreadPool(bool)+60)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 0000000000080340  /apex/com.android.runtime/lib64/bionic/libc.so (syscall+32)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   at libcore.io.ForwardingOs.poll(ForwardingOs.java:169)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   at m.client.android.library.core.lws.webserver.WebServer.run(WebServer.java:94)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   native: #05 pc 00000000000137a4  /system/lib64/libutils.so (android::Thread::_threadLoop(void*)+284)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   | held mutexes=
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   at java.util.concurrent.locks.LockSupport.parkNanos(LockSupport.java:230)
2020-09-05 12:03:11.145 17587-17587/[Package경로가림]: runtime.cc:642]   native: #00 pc 00000000000cee68  /apex/com.android.runtime/lib64/bionic/libc.so (__epoll_pwait+8)
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   - waiting on an unknown object
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642] 
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17636/stack)
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   at android.os.HandlerThread.run(HandlerThread.java:67)
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   kernel: (couldn't read /proc/self/task/17645/stack)
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   | state=S schedstat=( 148382995 46734960 191 ) utm=11 stm=3 core=1 HZ=100
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000001f20ae4  /data/app/com.google.android.webview-qtZ0fK2pRnM116ShptNn4Q==/base.apk!libmonochrome.so (offset 2c4000) (???)
2020-09-05 12:03:11.146 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17667 nice=0 cgrp=default sched=0/0 handle=0x72aa2add50
2020-09-05 12:03:11.147 17587-17587/[Package경로가림]: runtime.cc:642]   - waiting on <0x038067b3> (a java.lang.Object)
2020-09-05 12:03:11.147 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17649 nice=0 cgrp=default sched=0/0 handle=0x72b179ed50
2020-09-05 12:03:11.147 17587-17587/[Package경로가림]: runtime.cc:642]   native: #03 pc 0000000001f20ae4  /data/app/com.google.android.webview-qtZ0fK2pRnM116ShptNn4Q==/base.apk!libmonochrome.so (offset 2c4000) (???)
2020-09-05 12:03:11.147 17587-17587/[Package경로가림]: runtime.cc:642]   at Wi.run(chromium-TrichromeWebViewGoogle.aab-stable-1:2)
2020-09-05 12:03:11.147 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x728b198000-0x728b19a000 stackSize=1039KB
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   native: #02 pc 00000000000e30d0  /apex/com.android.runtime/lib64/bionic/libc.so (pthread_cond_timedwait+120)
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   at java.lang.Object.wait(Native method)
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   at android.os.MessageQueue.nativePollOnce(Native method)
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   | sysTid=17772 nice=0 cgrp=default sched=0/0 handle=0x732092dd50
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   | stack=0x7ffdefe000-0x7ffdf00000 stackSize=8192KB
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   native: #06 pc 0000000000379554  /apex/com.android.runtime/lib64/libart.so (art::JavaVMExt::JniAbortV(char const*, char const*, std::__va_list)+108)
2020-09-05 12:03:11.148 17587-17587/[Package경로가림]: runtime.cc:642]   native: #13 pc 0000000000140350  /apex/com.android.runtime/lib64/libart.so (art_quick_generic_jni_trampoline+144)
2020-09-05 12:03:11.149 17587-17587/[Package경로가림]: runtime.cc:642]   native: #27 pc 00000000005a3948  /apex/com.android.runtime/lib64/libart.so (MterpInvokeSuper+2312)
2020-09-05 12:03:11.149 17587-17587/[Package경로가림]: runtime.cc:642]   native: #42 pc 00000000005a5838  /apex/com.android.runtime/lib64/libart.so (MterpInvokeStatic+1136)
2020-09-05 12:03:11.149 17587-17587/[Package경로가림]: runtime.cc:642]   native: #63 pc 00000000002dedc4  /apex/com.android.runtime/lib64/libart.so (bool art::interpreter::DoCall<false, false>(art::ArtMethod*, art::Thread*, art::ShadowFrame&, art::Instruction const*, unsigned short, art::JValue*)+900)
2020-09-05 12:03:11.387 17587-17587/[Package경로가림] A/libc: Fatal signal 6 (SIGABRT), code -6 (SI_TKILL) in tid 17587 ([Package경로가림]), pid 17587 ([Package경로가림])
```

## 추가중...