# 환경
>tomcat9, springFramework, linux(3.10.0-1062.4.1.el7.x86_64)  
>android Studio, gradle-6.0.1

<p>

# 정보

|명칭|설명|
|----|----|
|Android BuildGradle시 유용한 정보 | https://simsi6.tistory.com/39 |
|Android BuildGradle시 유용한 정보(Flavors) |https://zerobrain.tistory.com/43|
|Android appName 바꾸기 | 참고 : https://ask.xiaolee.net/questions/1083092 <br> strings.xm을 buildType마다 나누어서 이름을 변경할 수 있다.|
|Android 앱을 여러가지로 설치 | 참고 : https://gorakgarak.tistory.com/763 <br>AndroidManifest.xml에서 참고하는 android:authorities 가 buildType등으로 스위칭 될 수 있게 값을 주면 된다.|


## 내부망으로 안드로이드 스튜디오 환경을 그대로 옮기기.
> 망이 단절되어 있는 경우. 그런데, 정말 개발은 해야하는 경우  
> 옮겨야 할 폴더를 정리해놓았다.

```xml

* 주의, 그대로 옮겨야 한다. 경로가 하나라도 안 맞으면 오류 빵빵 터짐.
 (사용자명이 다르면... 애도. 잘 잡아보길 바람.)

* C:\ 에 바로 안드로이드 스튜디오가 있다고 가정.
      에 workspace가 있다고 가정

옮길대상
C:\android-studio\
C:\workspace\

C:\User\{사용자}\AppData\Local\Android\   ==> 통째로 옮겨야 한다. (안에 SDK가 있다.)(핵심은 SDK폴더이다. 다른건 복사안하더라도 SDK폴더는 복사해야한다.)
C:\User\{사용자}\.android\
C:\User\{사용자}\.AndroidStudio4.0\  ==> 4.0일수도 있고 버젼이 살짝 다르다.
C:\User\{사용자}\.gradle\   ==> 다른 프로젝트에서도 사용하고 있다면... 얘가 알아서 잘 구분해줄것이다.

총 6개 폴더를 옮겨야한다.
특히, C:\User\{사용자}\AppData\Local\Android\ 폴더는 잘못 옮기면 테스트뿐만 아니라 빌드시 심히 괴롭다.

{사용자} 폴더에 들어가는 데이터가 상당하다.
gradle로 땡기고,
SDK를 받는데

그 폴더만 합치면 수GB가 된다.


*gradle 에 의존성이 변경되면 해당 과정을 다시 진행해야한다.
 그게 귀찮다면 최대한 의존성을 추가해 플러그인을 아주 많이 긁어 오던가.

 로컬에 저장소를 따로 구축해서 필요한 플러그인을 그 때 그 때 넣어주면 된다.

```

## 프로젝트에 라이브러리 추가하기
>간단함.

```xml

Android Studio 
-> File 
-> Project Structure... 
-> Dependencies
-> Dependency 그룹의 '+' 버튼을 클릭하여 '라이브러리'위치 확인 (jar등등 파일이 있는 위치)
-> 추가후 'OK' 나 'Apply' 클릭
-> Gradle Sync후 완료됨.

ps. 추가시, Configuration을 잘모르겠다면, implemetation으로 선택할 것
(자세한 건, Gradle로 검색해 차이점 파악하기)

```

## gradle-wrapper 로컬 설정
> gradle-..-all.zip 파일을 로컬에 세팅한 경우<br>

gradle파일을 적당한 위치에 두고, <br>
(ex. D:\gradle-5.4.1-all.zip)
<p>
androidStudio프로젝트의 gradle-wrapper.properties 파일을 수정한다.<br>

<p>

|수정항목|내용|
|---|---|
|distributionUrl  | file\:/d:/gradle-5.4.1-all.zip |

<p>

gradle sync를 진행한다.


<p>

## 안드로이드 앱이 32/64bit 확인 및...
>참고 : https://codechacha.com/ko/support-64-bit-app-in-android/ <br>
><br>
>참고 : https://developer.android.com/ndk/guides/abis?hl=ko <br>
>참고 : http://www.masterqna.com/android/654/armeabi%EC%99%80-armeabi-v7a%EC%9D%98-%EC%B0%A8%EC%9D%B4%EB%A5%BC-%EC%95%8C%EB%A0%A4%EC%A3%BC%EC%84%B8%EC%9A%94-%E3%85%A0%E3%85%A0 <br>
> └ armeabi 와 armeabi-v7a 차이점 <br>

```xml

플랫폼	32비트 라이브러리 폴더 이름	64비트 라이브러리 폴더 이름
ARM	armeabi-v7a	                arm64-v8a
x86	x86	                        x86_64

// armeabi, armeabi-v7a 차이점
// ABI : Application binary interface 
//       프로세서와 OS간을 주로 연결해주는 낮은 레벨 인터페이스
//       ARM기반 cpu와 x86기반 cpu 사이를 abi로 중재.
//       이는 Opcode(기계어)가 서로 다르기 때문
//
//       그래서, armeabi-v7a와 armeabi는 단지 버젼 차이뿐.
//       ABI로서 동작하는 기능은 둘 다 동일함.
//       (차이가 있다면, v7a에서 neon 명령어셋 추가등으로 인해 멀티미디어 성능이 향상됨.)
//       (자세한 내용은 위 링크 참고)

```

2019년부터 구글앱스토어의 정책이 64Bit지원 앱에 한해서만 올릴 수 있도록 정책이 변경되었다.<br>
Only 자바코드라면 상관없지만, 네이티브(so, dll)같은 파일은 녀석을 생성할 당시 컴파일 환경(32/64)에 따라 사용이 제한될 것 같다.<br>

*현 모바일 프로젝트에서 Asis플러그인을 적용하던 중, 32/64bit와 관련하여 앱 구동중 crash가 발생한다.<br>

<p>

## Gradle빌드시 release, debug / Flavor 설정
> APK생성시, 옵션을 줘서 배포용, 디버그용을 분리할 수 있다.<br>
> 아래 참고.<br>

### debug/release 설정
```xml
//File : build.gradle

android {
    ...

    buildTypes {
        release {
            debuggable false
        }

        debug {
            debuggable true
        }
    }
}

/////////////////////////////////////////////////////////////////////////////////////////////////
// buildTypes에 release, debug같이 정의를 하면, APK생성시 참조 및 반영된다.
// 특히, chromeDebug같은 옵션을 사용하는 경우. 배포용으로는 false를 줄 수 있도록 로직을 구성할 수 있다.
// Activity.java
public void onCreate(Bundle savedInstanceState) {
 ...

 // Build.gradle에 설정된 DEBUG값을 체크하여 배포판에서는 디버깅을 막을 수 있다.
 if(BuildConfig.DEBUG){
    WebView.setWebContentsDebuggingEnabled(true);
 }

 // 킷캣이상 체크가 필요한 경우.
 if(BuildConfig.DEBUG && Build.VERSION.SDK_INT > Build.VERSION_CODES.KITKAT){
    WebView.setWebContentsDebuggingEnabled(true);
 }


   ...
}

```

### Flavor 설정
> 프로젝트 내에서는 개발(Dev) / 테스트(Stg) / 운영(Real) 세가지로 나누어 빌드할 필요가 있다.<br>
> 더 규모가 큰(다국적) APP의 경우에는 국가별로 빌드를 나누어 하는 것 같다. (kor / usa / jp / ru / eu ...) <br>
> 아래 경우는 Stg/Real로 나누어 빌드한 경우이다. <br>

```xml
//File : build.gradle

android {
    ...

    // 위치는 자유롭지만, 잘 보이는데 Flavors를 정의하는 게 좋을 듯 하다.
    productFlavors {
        stg {
            applicationId "com.app.example.stg"
            versionName "1.0.0"
        }

        real {
            applicationId "com.app.example.product"
            versionName "1.0.0"
        }
    }

    ...

    // soruceSets에서 buildtype 및 flavor에 따른 빌드환경 정의
    sourceSets {
        main {
            manifest.srcFile 'AndroidManifest.xml'
            java.srcDirs = ['src']

                ...

                res.srcDirs = ['res', 'resShield']
        }

        // 주의할 점은, gradle-6.4에서 productFlavors를 모두 생략시 SourceSets에 지정한 폴더가 아닌, 첫번째로 잡히는 폴더의 리소스를 apk에 말아버린다.
        // 해당Gradle버전 사용 시, 확인한 오류사항이며.
        // 
        //  sourceSets에서는 stg만,
        //  buildType에서는 productFlavors.stg 같이 FullName을 입력해야 Build Fail 및 오동작을 하지 않는다.
        //  (오류내용이 No signature of method : build_8lw8dfg4654435mgby0stj.android() is applicable for argument types : (build_81... )
        //  라서 잘 모르겠다.

        debug {
            stg {
                assets.srcDirs = ['assets/debug/stg']
            }
            real {
                assets.srcDirs = ['assets/debug/real']
            }
        }

        release {
            stg {
                assets.srcDirs = ['assets/release/stg']
            }
            real {
                assets.srcDirs = ['assets/release/real']
            }
        }
    }

    // buildType에서 buildType 및 flavors에 따른 빌드환경 정의
    buildTypes {
        debug {
            stg {
                debuggable true...
            }
            real {
                debuggable true...
            }
        }

        release {
            stg {
                debuggable true...
            }
            real {
                debuggable false...
            }
        }

        ...

    }
}

```

## Gradle빌드시 defaultConfig설정 (feat.applicationId)
>기본 설정값을 세팅하는 옵션이 존재한다. <br>
>여기서는 이걸로 Flavor과 연동하여 세팅하는 방법을 기술한다. <br>

```xml// build.gradle

android {
    ...
    defaultConfig {
        minSdkVersion 14
        targetSdkVersion 28
        applicationId "com.app.example"
    }

    ...

    productFlavors {
        stg {
            applicationIdSuffix ".stg"
            versionName "1.0.0"
        }
        real {
            applicationIdSuffix ".real"
            versionName "1.1.0"
        }
    }

    ...

}

// Flavors stg로 빌드시, appId는 "com.app.example.stg"
// Flavors real로 빌드시, appId는 "com.app.example.real"

```

<p>

## gradle 명령어 공유.
> 아래 자주 쓰일 것 같은 gradle 명령어를 공유한다. <br>
> 참고 : http://abh0518.net/tok/?p=491  <br>

```xml
// 기본적으로 build시, Flavor와 BuildType을 구분하여 진행한다.

gradlew assembleproductDebug // ==> flavor : product , buildType : debug로 build하라는 의미.
gradlew assemblestagingDebug -x test // ==> flavor : staging, buildType : debug로 build 하고,
                                     //              test코드는 검사하지 말고 build하라는 의미.
// 자세한 건, 링크를 참고
```

<p>

## 3rd Party 라이브러리 자원 위치

```xml
안드로이드 폴더 구조를 보면, root하위에 'res'폴더가 있다.
그 하위에 anim, drawable-hdpi, ... ,layout 등등이 존재한다.
(또, 그 하위에 자잘한 파일들이 정~말 많다.)

솔루션 업체에서 제공해주는 파일에도 그러한 자원이 포함되어있다.
이걸 모두 'res'에 뚜드러박으면 나중에 운영유지하기가 곤란하다.

그래서, 솔루션 업체의 'res'는 따로 분리해 관리가 필요하다.

예를 들어,
앱백신(Vaccine)이라면,

1. res는 'resVaccine'로 따로 명칭을 두어 안드로이드 프로젝트 root하위에 둔다.
2. 이 리소스를 build.gradle에 등록해둔다.
   android {
       compileSdkVersion 28

       ...

       sourceSets {
           main {
               manifest.srcFile 'AndroidManifest.xml'
               java.scrDirs = ['src']

                   ...

                   res.srcDirs = ['res', 'resVaccine'] // <== 이 부분이다. 자원이 하나라면 'res'만 쓰면 되고, 
               // 점점 늘어나면 ','로 구분하여 폴더명을 넣어주면 된다.
           } // main
       } // sourceSets
   } // android

// 자세한 건, build.gradle에 대해 구글링을 하면 된다.
```

<p>

## Build APK 기능
> 안드로이드 스튜디오의 Build APK는 '▶' 을 통한 앱 테스트와 기능적으로 조금 차이가 있다.<br>
> <br>
> '▶'와 Build APK의 결정적인 차이는 지원환경이다.<br>
> '▶'는 64Bit를 기본으로 지원한다. 아마 테스트이고, 최신폰 기준인지 몰라도 64Bit 라이브러리만 탑재한다.<br>
> 그래서, 32Bit 환경만 지원하는 App테스트시 so파일을 못찾는등의 문제가 발생할 수 있다.
> <br>
> 반해, Build APK는 일단 모든 환경에서 지원이 가능하도록 라이브러리를 탑재한다. <br>
> 실제, '▶'로 되지 않던 테스트가 Build APK를 통해 만들어진 APK로 설치 및 실행이 가능했다. <br>
> <br>
> Analyze APK...를 통해 확인해봐도, lib 폴더에서 확연한 차이가 있다.<br>
> '▶'는 32Bit라이브러리를 통째로 탑재하지 않았는데, <br>
> Build APK는 32Bit라이브러리도 탑재했다. 만약, build.gradle에 '▶' 환경에서도 32Bit라이브러리가 탑재되도록 하는 옵션이 있다면<br>
> 찾아봐야겠지만, gradle는 프로젝트 관리툴이라서 테스트 기능을 컨트롤 할 수 있을지는 모르겠다.<br>

<p>

# 문제
## 앱이 설치되지 않았습니다. (패키지 파싱 에러)
### 1. 대중적인 옵션
> 대부분은 안드로이드8 이상부터 구글의 보안정책변경으로 인해 발생하는 문제로 정의하고 있다.<br>
> 아래 URL 참고<br>
> https://doctorson0309.tistory.com/532 <br>
> https://www.google.com/search?rlz=1C1GCEU_koKR902KR902&q=%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C+10+%EC%95%B1%EC%9D%B4+%EC%84%A4%EC%B9%98%EB%90%98%EC%A7%80+%EC%95%8A%EC%95%98%EC%8A%B5%EB%8B%88%EB%8B%A4&sa=X&ved=2ahUKEwi8gtn5sKHsAhXSA4gKHbLBAScQ1QIoAXoECAsQAg&biw=1680&bih=939 <br>

<p>

### 2. 앱을 생성하는 방식 변경
> 위의 방법으로 해결되지 않은상황에서 찾은 방법 <br>
> 환경 : AndroidStudio <br>

```xml
메뉴 -> Build -> Build Bundle(s) / APK(s) -> Build APK(s)

로 생성시, 용량이 조금 더 늘어나지만 ( 경험상 20% )
테스트 폰 상관없이 설치하는데 '타이틀'의 오류가 나지 않았다.
```
<p>

### 3.앱의 자동업데이트 적용시 발생하는 문제라면.
>참고1 : https://juyoung-1008.tistory.com/53 <br>
>참고2 : https://stackoverflow.com/questions/34023452/flag-activity-new-task-and-flag-activity-clear-task-acts-weird <br>

```xml
// APP를 다운로드 하는 부분까지는 정상동작한다.
// 하지만, 받은 그 앱을 실행하려는 순간 파싱에러가 발생한다.
// 그 경우 위의 '참고'링크를 보면 된다.

final Intent intent = new Intent(Intent.ACTION_VIEW);
intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);   //<== '요 부분'이 핵심으로 보인다.

// '요 부분'의 값에 따라 에러가 발생할 수도 있다.
// 일단, 내가 겪은 오류로는 '패키지를 파싱하는 중 문제가 발생했습니다.' 였다.
// FLAG_ACTIVITY_CLEAR_TOP이 아닌
// FLAG_ACTIVITY_NEW_TASK를 지정하더니 발생했다고 한다.

// 나 역시, 겪은 문제는 맞지만.
// 모든 폰에서 일어나는게 아니라. 일부 스마트폰에서 간헐적으로 위의 오류가 발생했다.
// Note8, S9, A8,... 등등의 테스트를 진행했지만, 패키지 파싱에러가 난 건.

// LG X6 2019년 버젼이었다. 정말 최신인데, LG 이러기냐. (OS가 32Bit던데 이거 때문이지 않을까란 의심도 들었다.)

// 20.10.27. 아직 수정은 하지 않은 상태이다. 될지 안될지는 모르겠지만,
//           테스트 해보고, 이 글이 업데이트 되지 않는다면 잘 되는거라 봐도 되겠다.

```

<p>

## Could not find method android() for arguments
> build.gradle 설정확인필요 <br>

```xml
// build.gradle 에 아래 문구가 있는지 확인한다.

apply plugin: "com.android.application"


// 있으면 android {...} 블록이 정의되어있는지 확인한다.
// 아래처럼 정의되어 있어야 한다.

android {
    compileSdkVersion 17
    buildToolsVersion '23.0.0'
}

```

참고 : https://stackoverflow.com/questions/37250493/could-not-find-method-android-for-arguments

<p>

## Failed to parse XML in AndroidManifest.xml
> 1. 먼저 xml태그가 잘 닫혀있는지 확인 <br>
> 2. 가끔 build.gradle 과 헷갈려서 주석을 <!-- --> 이 아닌 //로 달아놓은 경우가 있다.<br>
>    확인해서 수정할 것.(어떤 개발자가 주석을 저렇게 달아서 계속 헤맸다.)
<p>
참고 : https://stackoverflow.com/questions/55771062/how-to-solve-failed-to-parse-xml-in-androidmanifest-xml
<p>

## Invalid ID 0x00000000.

> 위의 오류와 함께.<br>
> Java.lang.RuntimeException : Unable to start activity ComponentInfo{블라블라...} : android.content.res.Resources$NotFoundException:...<br>
> 오류메시지가 나타나면.<br>
> <p>
> res폴더하위 layout에 Activity에 대한 설계(xml)파일이 빠져있는지 먼저 확인한다.<br>
> <p>
> 해당오류의 이유는.<br>
> 액티비티에서 setContentView를 하려는데, R.id 에 해당하는 xml파일을 못찾아서 발생하는 오류이기 때문이다.


## 추가중...