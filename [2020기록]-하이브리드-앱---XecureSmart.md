# 환경
>tomcat9, springFramework, linux(3.10.0-1062.4.1.el7.x86_64)  
>android Studio, gradle-6.0.1

# 참고URL
|설명|주소|
|----|----|
|WebView 초기설정 | https://thdev.tech/androiddev/2016/08/11/Android-WebView-JavascriptInterface-Example/ |
|Context | https://shinjekim.github.io/android/2019/11/01/Android-context%EB%9E%80/ |
|a|a|

# 문제내용
## gradle을 외부망에서 받을 수 없음.

>인터넷에 많은 해결책이 있다. 그걸 참고하도록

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

## 추가중...