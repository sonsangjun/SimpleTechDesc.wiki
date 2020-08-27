# 1. 환경

>(Angular9, Morpheus(EclipseIDE기반)

<br/><br/>

# 2. 내용

## Unable to resolve target 'android-26'
> 안드로이드SDK중 26버젼에 해당하는 SDK가 깔려있지 않아 생기는 문제.

<br/>

## dx.jar 관련문제
### * fail load dx.jar ...
>모피어스IDE에 맞는 dx.jar를 적용할 것.  
>주변 공통팀이나 PL에게 요청하면 알려줄 것.  
>(모르면... 업체에게 물어봐야지 뭐.)  
<br/>
dx.jar파일은 프로젝트에 따라 다르겠지만  

android-26 기준.   

`상대경로\android-sdk-windows\build-tools\26.0.3\lib\`

에 위치한다.



### * Dx unsupported class file version 52.0


<br/>

## invalid resource directory name C:\\... 

<br/>

## C:\\... error: Invalid filename. unable to add. (파일명이 깨짐.)
>이런 경우 파일명이 한글인 경우가 대부분이다.  
>해당IDE에서는 한글로 구성된 파일이름을 지원하지 않는다.  
>asset폴더내에 한글명 파일을 영어로 변경해야한다.  
>안하면 피곤함. 꼭 하셈. (2020년 기준)
<br/>
asset에 들어가는 웹 자원은 angular의 package.json, angular.json에 정의된 내용을 기준으로 배포된다.  

먼저, angular9 프로젝트의 웹자원중에 한글명을 먼저 확인하고 ng build를 진행한다.

*angular.json의 outputPath 확인. (계층구조 : projects.(사용자정의).architect.build.option.outputPath)

## 모피어스 Gradle 전환시 문제점

### 1. AndroidStudio로 열었을 때, gradle 오류.
> 그 전에 확인해야할 점.<br>
> 1. 인터넷이 연결되어 있는지? <br>
<br>

연결되어있음을 확인했다면, 다음을 진행.

```xml
- 안드로이드스튜디오를 종료한 후, 다시 켜본다.
- 인터넷을 통해 Gradle로 땡겨올 수 없는 라이브러리가 있는지 확인한다.
  있으면, Project Structure 세팅을 통해 추가한다. ([2020기록] 안드로이드 스튜디오(Android Studio) 참고)


* 특별한 일이 없으면, 빌드가 정상적으로 이루어진다.

```

