# 환경
>tomcat9, springFramework, linux(3.10.0-1062.4.1.el7.x86_64)  
>android Studio, gradle-6.0.1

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



## 추가중...