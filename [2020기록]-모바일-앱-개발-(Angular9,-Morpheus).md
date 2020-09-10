# 0. 환경

>(Angular9, Morpheus(EclipseIDE기반)

# 1. 참고
|명칭|설명|
|----|----|
|개행(줄바꿈) 방식|https://technote.kr/300|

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

## 모피어스 원본 라이센스와 다르다는 메시지
> Git이나 Svn같은 형상관리툴로 작업한 프로젝트를 checkout 받았을때 발생했던 문제다. <br>
<p>
먼저 살펴볼 파일은 `assets/www/mcore.mobile.lic` <br>

```xml

메모장말고 notepad++ 같은 에디터 툴로 원본과 checkout으로 받은 파일을 비교해보니.

원본 Size : 2288 byte 
cout Size : 2295 byte 

두 파일이 동일한 내용임에도 사이즈가 달라, 더 자세히 보니.

원본 Size : Unix(LE)
cout Size : windows(CR LE)

사이즈가 차이나는 부분이 개행문자열로 추측된다.
설마, 라이센스 진위여부를 먼저 사이즈로 체크하는 건가...? 

싶어서 바꿔치기 했는데,
2288로 바꿔치기 하니, 된다.

project checkout받을때, 텍스트 파일 내부 개행방식까지 바꿔 버리는게 문제인지.
아니면, 단순히 먼저 Size를 체크하여 진위여부를 확인하는게 문제인지... 아이참.
```

결론 : Unix(LE)로 개행(줄바꿈)하는 파일로 lic파일을 교체한다.


## Plugin 적용
> HttpPlugin같이 MorpheusPlugin을 상속받는 Class를 등록하려면 절차가 있다.<br>

```xml

0. 대상이 HttpPlugin.java 인경우 (MorhpeusPlugin을 상속받는)

1. HttpPlugin.java 파일과 그놈과 연관된 모든 Java,jar를 Import한다.
   해당파일과 엮인것도 있고,
   ExtendWNInterface에 빠진 Method도 넣어야한다. (HttpPlugin.java가 호출하는)

   jar는 프로젝트 속성에서 Java Build Path를 수정한다. (추가 뿐만 아니라 order export도 체크해야한다.)

2. Manifest.xml 에 추가한다.
   추가위치는 <plugin> ... </plugin> 사이다.

   <plugin>
     <path> com.aaa.bbb.ccc.plugin.HttpPlugin </path>
   </plugin>   

3. Build And install 한다.
4. App의 Inspect를 통해 M.excute("함수명",{...}); // {...}는 파라메터
   테스트 한다. 대부분 success, fail을 통해 콜백함수를 호출한다.

```