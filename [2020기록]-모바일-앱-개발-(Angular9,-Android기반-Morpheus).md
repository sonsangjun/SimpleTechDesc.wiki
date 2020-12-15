# 0. 환경

>(Angular9, Morpheus(EclipseIDE기반)(Android기반)

# 1. 참고
|명칭|설명|
|----|----|
|개행(줄바꿈) 방식|https://technote.kr/300|
| npm 내용 | package.json이 존재시, npm install 로 node_module을 받을 수 있음.<br>그 전에 node.js가 설치되어 있어야 함.<br>(리파지토리 ssl없이 진행설정) npm set strict-ssl false |
| openssl | 참고 : https://blusky10.tistory.com/352 <br>https로 접속이 필요한 경우, 인증서가 필요. 인증서 사이트에 등록이 아닌, 그냥 임의로 테스트 진행시. 인증서 생성필요<br>(CRT생성)openssl req -new -x509 -newkey rsa:2048 -sha256 -nodes -keyout localhost.key -days 3560 -out localhost.crt -config certificate.cnf|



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
<p>

## 리소스 배포하기
> 모피어스의 독자적인 리소스 배포방식이 존재하므로 여기 기술한다.<br>

```xml
1. manifest.xml의 target tag의 값을 app->doc로 변경.
2. 배포할 리소스를 압축한다. (최상위 경로는 res)
2.1. 만약, angular같은 웹프레임워크를 사용하고, node.js를 이용한 환경이 구축되어 있다면,
     아마 담당자가 ng build를 통해 배포경로로 파일을 생성하도록 설정을 잡았을 것이다.
     여튼, 이런 경우라도 해당 폴더가서 zip파일을 만들면된다.

     (*주의 zip의 최상위 경로는 무조건 res로 잡아야한다. 안 그러면 오동작함.)

3. 웹 브라우저를 통해 모피어스 서버에 접속한다.
   Url를 모르면 담당자에게 물어봐서 들어가라.

4. 사이트에 접속했으면, 로그인하고.
   '모바일관리' -> '리소스 업로드'로 이동

   해당화면에서 zip파일을 올린다.

   업로드가 완료되면, 팝업이 하나 나타난다.
   파일목록 보기가 조금 껄끄러우면,
   '트리보기'를 통해 트리형태로 확인한다.

   별문제없으면, 전부 체크하고 '확인'을 클릭한다.   

5. '리소스 관리' 화면으로 이동하여,
   목록의 데이터를 확인한다.

   확인후, 배포를 진행한다.
   배포시, 팝업이 뜰텐데,
   팝업에 내용을 적당히 입력하고 배포를 진행한다.

5.1. 여기서 배포방법이 여러가지가 있다.
     * 전체배포
       그냥 이전 리소스를 포함한 전부 배포처리한다.
       무식한 방법이라, 리소스 업데이트시 조금 오래걸릴 수 있다.
       하지만, 가장 깔끔한 방법이다.

     * 선택배포(조회선택배포 등등...)
       모든 리소스 배포가 어렵다면, 자원을 선택해서 배포하는 방법이다.
       리소스 업데이트시 부담이 적을 것 같지만, 실수로 리소스를 빠뜨리면...

6. '배포 관리' 화면으로 이동하여,
   방금 올린 버젼 아무거나 선택하여 '사용'으로 변경
   그리고, 이전 버젼 아무거나 선택하여 '중지'로 변경해준다.

7. 여기까지 웹브라우저에서 할일은 끝났다.
   스마트폰 APP에서 실제 리소스 업데이트가 이루어지는지 확인하면 된다.

* APP에서 리소스 배포절차를 진행했음에도 리소스 업데이트가 이루어 지지않은 것 같다면.
  APP내부의 assets폴더에 리소스 배포시 올렸던 파일과 비슷한 파일이 존재하는지 먼저 체크한다.

  모피어스 솔루션이 target을 아무리 doc로 바꾸어도,
  리소스 자원을 APP내부를 먼저 뒤져서 실행하는 걸로 보인다.

  APP내의 assets는 intro.html과 모피어스JS파일만 남기고 전부 제거해야한다.
  (ABL프로젝트시, assets/res/www/assets, assets/res/www/intro.html를 제외한 나머지 파일을 전부 제거했다.)
  (assets/res/www/assets 내부에 모피어스JS파일이 존재한다.)

```

<br/><br/>

# 2. 내용
## Selector클릭시, $event Object내용
> angular9기준, 파라메터에 명시적으로 $event를 준 경우<br>
> Input같은 Tag에 focus이벤트를 걸어두고 포커싱을 줄때 들어오는 파라메터<br>

```xml
Arguments [FocusEvent, callee: (...), Symbol(Symbol.iterator): ƒ]
0: FocusEvent
bubbles: false
cancelBubble: false
cancelable: false
composed: true
currentTarget: null
defaultPrevented: false
detail: 0
eventPhase: 0
isTrusted: true
path: (10) [input.ng-pristine.ng-valid.ng-touched, p, div.login_box, div#content.pd32, viw-login, app-root, body, html, document, Window]
relatedTarget: input.ng-pristine.ng-valid.ng-touched
returnValue: true
sourceCapabilities: InputDeviceCapabilities {firesTouchEvents: true}
srcElement: input.ng-pristine.ng-valid.ng-touched
	accept: ""
	accessKey: ""
	align: ""
	alt: ""
	ariaAtomic: null
	ariaAutoComplete: null
	ariaBusy: null
	ariaChecked: null
	ariaColCount: null
	ariaColIndex: null
	ariaColSpan: null
	ariaCurrent: null
	ariaDescription: null
	ariaDisabled: null
	ariaExpanded: null
	ariaHasPopup: null
	ariaHidden: null
	ariaKeyShortcuts: null
	ariaLabel: null
	ariaLevel: null
	ariaLive: null
	ariaModal: null
	ariaMultiLine: null
	ariaMultiSelectable: null
	ariaOrientation: null
	ariaPlaceholder: null
	ariaPosInSet: null
	ariaPressed: null
	ariaReadOnly: null
	ariaRelevant: null
	ariaRequired: null
	ariaRoleDescription: null
	ariaRowCount: null
	ariaRowIndex: null
	ariaRowSpan: null
	ariaSelected: null
	ariaSort: null
	ariaValueMax: null
	ariaValueMin: null
	ariaValueNow: null
	ariaValueText: null
	assignedSlot: null
	attributeStyleMap: StylePropertyMap {size: 0}
	attributes: NamedNodeMap {0: _ngcontent-nmw-c69, 1: type, 2: maxlength, 3: placeholder, 4: ng-reflect-maxlength, 5: ng-reflect-model, 6: class, _ngcontent-nmw-c69: _ngcontent-nmw-c69, type: type, maxlength: maxlength, placeholder: placeholder, ng-reflect-maxlength: ng-reflect-maxlength, …}
	autocapitalize: ""
	autocomplete: ""
	autofocus: false
	baseURI: "https://localhost:4200/"
	checked: false
	childElementCount: 0
	childNodes: NodeList []
	children: HTMLCollection []
	classList: DOMTokenList(3) ["ng-pristine", "ng-valid", "ng-touched", value: "ng-pristine ng-valid ng-touched"]
	className: "ng-pristine ng-valid ng-touched"
	clientHeight: 50
	clientLeft: 0
	clientTop: 0
	clientWidth: 294
	contentEditable: "inherit"
	dataset: DOMStringMap {}
	defaultChecked: false
	defaultValue: ""
	dir: ""
	dirName: ""
	disabled: false
	draggable: false
	elementTiming: ""
	enterKeyHint: ""
	files: null
	firstChild: null
	firstElementChild: null
	form: null
	formAction: "https://localhost:4200/login"
	formEnctype: ""
	formMethod: ""
	formNoValidate: false
	formTarget: ""
	height: 0
	hidden: false
	id: ""
	incremental: false
	indeterminate: false
	innerHTML: ""
	innerText: ""
	inputMode: ""
	isConnected: true
	isContentEditable: false
	labels: NodeList []
	lang: ""
	lastChild: null
	lastElementChild: null
	list: null
	localName: "input"
	max: ""
	maxLength: 20
	min: ""
	minLength: -1
	multiple: false
	name: ""
	namespaceURI: "http://www.w3.org/1999/xhtml"
	nextElementSibling: null
	nextSibling: null
	nodeName: "INPUT"
	nodeType: 1
	nodeValue: null
	nonce: ""
	offsetHeight: 50
	offsetLeft: 33
	offsetParent: div#content.pd32
	offsetTop: 194
	offsetWidth: 294
	onabort: (...)
	onanimationend: (...)
	onanimationiteration: (...)
	onanimationstart: (...)
	onauxclick: (...)
	onbeforecopy: (...)
	onbeforecut: (...)
	onbeforepaste: (...)
	onbeforexrselect: null
	onblur: (...)
	oncancel: (...)
	oncanplay: (...)
	oncanplaythrough: (...)
	onchange: (...)
	onclick: (...)
	onclose: (...)
	oncontextmenu: (...)
	oncopy: (...)
	oncuechange: (...)
	oncut: (...)
	ondblclick: (...)
	ondrag: (...)
	ondragend: (...)
	ondragenter: (...)
	ondragleave: (...)
	ondragover: (...)
	ondragstart: (...)
	ondrop: (...)
	ondurationchange: (...)
	onemptied: (...)
	onended: (...)
	onerror: (...)
	onfocus: (...)
	onformdata: null
	onfullscreenchange: (...)
	onfullscreenerror: (...)
	ongotpointercapture: (...)
	oninput: (...)
	oninvalid: (...)
	onkeydown: (...)
	onkeypress: (...)
	onkeyup: (...)
	onload: (...)
	onloadeddata: (...)
	onloadedmetadata: (...)
	onloadstart: (...)
	onlostpointercapture: (...)
	onmousedown: (...)
	onmouseenter: (...)
	onmouseleave: (...)
	onmousemove: (...)
	onmouseout: (...)
	onmouseover: (...)
	onmouseup: (...)
	onmousewheel: (...)
	onpaste: (...)
	onpause: (...)
	onplay: (...)
	onplaying: (...)
	onpointercancel: (...)
	onpointerdown: (...)
	onpointerenter: (...)
	onpointerleave: (...)
	onpointermove: (...)
	onpointerout: (...)
	onpointerover: (...)
	onpointerrawupdate: null
	onpointerup: (...)
	onprogress: (...)
	onratechange: (...)
	onreset: (...)
	onresize: (...)
	onscroll: (...)
	onsearch: (...)
	onseeked: (...)
	onseeking: (...)
	onselect: (...)
	onselectionchange: (...)
	onselectstart: (...)
	onstalled: (...)
	onsubmit: (...)
	onsuspend: (...)
	ontimeupdate: (...)
	ontoggle: (...)
	ontouchcancel: (...)
	ontouchend: (...)
	ontouchmove: (...)
	ontouchstart: (...)
	ontransitionend: (...)
	onvolumechange: (...)
	onwaiting: (...)
	onwebkitanimationend: (...)
	onwebkitanimationiteration: (...)
	onwebkitanimationstart: (...)
	onwebkitfullscreenchange: (...)
	onwebkitfullscreenerror: (...)
	onwebkittransitionend: (...)
	onwheel: (...)
	outerHTML: "<input _ngcontent-nmw-c69="" type="password" maxlength="20" placeholder="비밀번호" ng-reflect-maxlength="20" ng-reflect-model="Abllife1!" class="ng-pristine ng-valid ng-touched">"
	outerText: ""
	ownerDocument: document
	parentElement: p
	parentNode: p
	part: DOMTokenList [value: ""]
	pattern: ""
	placeholder: "비밀번호"
	prefix: null
	previousElementSibling: null
	previousSibling: null
	readOnly: false
	required: false
	scrollHeight: 50
	scrollLeft: 0
	scrollTop: 0
	scrollWidth: 294
	selectionDirection: "forward"
	selectionEnd: 9
	selectionStart: 9
	shadowRoot: null
	size: 20
	slot: ""
	spellcheck: true
	src: ""
	step: ""
	style: CSSStyleDeclaration {alignContent: "", alignItems: "", alignSelf: "", alignmentBaseline: "", all: "", …}
	tabIndex: 0
	tagName: "INPUT"
	textContent: ""
	title: ""
	translate: true
	type: "password"
	useMap: ""
	validationMessage: ""
	validity: ValidityState {valueMissing: false, typeMismatch: false, patternMismatch: false, tooLong: false, tooShort: false, …}
	value: "Abllife1!"
	valueAsDate: null
	valueAsNumber: NaN
	webkitEntries: []
	webkitdirectory: false
	width: 0
	willValidate: true
	__ngContext__: LComponentView_LoginComponent(368) [viw-login, TView, 147, LRootView(31), null, null, TNode, LCleanup(107), LoginComponent, {…}, AnimationRendererFactory, BaseAnimationRenderer, null, LContainer(11), LComponentView_Macm0208pComponent(64), LRootView(31), LComponentView_LoginComponent(368), null, 0, LQueries_, div#content.pd32, strong.certi_tit, text, div.login_box, p, input.ng-pristine.ng-valid.ng-touched, input.ng-pristine.ng-valid.ng-touched, p, input.ng-pristine.ng-valid.ng-touched, input.ng-pristine.ng-valid.ng-touched, div.login_util, input#id_memory.ng-untouched.ng-pristine.ng-valid, label, text, LContainer(11), button.btn_chg, text, LContainer(11), div.login_type, ul, li, button.shield, span, text, li, button.hphone, span, text, li, button.pattern, span, text, li, button.finger, span, text, section#pop-select-alternate.ui-popup, div.pop_slide.type_list.active, div.pop_head, strong.tit, text, div.pop_content, div.ect_login, div.etc_login_list, ul.li_link, LContainer(11), LContainer(11), LContainer(11), LContainer(11), div.btn_area, button.pop_close.m_under, text, section#pop-mdm-not-owner.ui-popup, div.pop_modal.modal_notice.no_scroll, div.pop_inner.active, div.pop_head, strong.tit, text, div.pop_content, div.main_noti.mb20, text, br, text, br, text, br, text, br, text, br, br, text, button.pop_close, text, section#pop-notice.ui-popup, div.pop_modal.modal_notice.no_scroll, div.pop_inner.active, div.pop_head, strong.tit, text, …]
	__zone_symbol__blurfalse: [ZoneTask]
	__zone_symbol__compositionendfalse: [ZoneTask]
	__zone_symbol__compositionstartfalse: [ZoneTask]
	__zone_symbol__focusfalse: [ZoneTask]
	__zone_symbol__inputfalse: [ZoneTask]
	__zone_symbol__ngModelChangefalse: [ZoneTask]
	__proto__: HTMLInputElement
target: input.ng-pristine.ng-valid.ng-touched
timeStamp: 4219.314999994822
type: "focus"
view: Window {parent: Window, opener: null, top: Window, length: 0, frames: Window, …}
which: 0
__proto__: FocusEvent
callee: (...)
length: 1
Symbol(Symbol.iterator): ƒ values()
get callee: ƒ ()
set callee: ƒ ()
__proto__: Object
```


<br/>

# 3. 문제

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

<p>

## 리소스를 업데이트 했음에도 이전 리소스내용이 나타나는경우.
>리소스 배포사이트에 계속 리소스 버젼을 올렸음에도 자꾸 과거버젼이 Webview에 나타나는 현상이 발생하면.<br>
>아래를 참고<br>

```xml
1. manifest.xml의 <mode>의 값과 서버mode값이 동일한 경우 (dev->개발, real->운영)
2. manifest.xml의 <target>의 값이 doc인경우.
3. 배포소스와 서버의 리소스가 동일한 경우. (사실 이건 체크할 필요도 없는게, 이런 상황이면 이 글을 안보겠지.)

-- 위의 세개는 모피어스 사이트에서 확인하는 공통사항이다. 
   아래는 본인이 삽질하다 찾은 사항이다.

4. 만약, 안드로이드 로그에 file:///android_assets/.../index.html 가 보인다면. (index.html은 intro.html에서 리소스 업데이트 성공시 이동하는 사이트)
   APP생성전에 assets 폴더 내에 모피어스JS와 intro.html만 제외하고 전부 제거한다.
   
   모피어스 내부로직을 알 수 없지만, data/{{appPackagePath}}/files/res/www/... 폴더를 참고하기 전에,
   APP내부 assets폴더를 참고하는 로직이 존재하여 그게 문제가 되는 걸로 보인다.

   원래는 배포전에 배포사이트에 올리던 리소스 전부를 APP생성시에도 기본 탑재 시켰었다.

   4의 해답이 성공적인경우, APP생성시 assets폴더내에 intro.html과 모피어스JS파일만 탑재할 것.
```

## 리소스업데이트 화면에서 멈추는 경우.
### 0. 화면상 스크립트 에러 확인.
>intro.html에서 Exception이 떠 있는지 확인한다. <br>
>예를 들어, M.onPage() 라던가...<br>
>그러한 에러는 모피어스 관련 Lib js가 삽입되지 않는 경우이다. 챙겨서 넣어주자.<br>
>그외 에러면, 잘 추적해보자.

<p>

### 1. intro.html의 M.net.res.update가 제대로 호출되는지 확인.
>가끔, flag값등을 통해 업데이트를 막아놓은 경우가 있다.
```xml
// 예시. ==> 해당값이 아래처럼 false로 되어있으면 업데이트가 막힌다.
let updateFlag = false;

if(updateFlag){
 M.net.res.update(...);
}

```

<p>

### 2. AutoUpdateSql.xml 같은 쿼리실행 Exception이 발생했는지 확인.
> 모피어스 서버가 죽었거나, 이중으로 떠 있는 경우 발생할 수 있는 에러이다.

```xml
// 안드로이드 Logcat에 SqlException이 떠 있는지 확인하고.
// AutoUpdateSql.xml 같은 자동업데이트를 암시하는 Sql에러가 있는지도 체크한다.
// (막상 닥쳐보면 무슨 말인지 알 수 있다.)

// 모피어스가 에러가 떠버리면 혼자 Native에서 먹어버리고 끝나버리기 때문에, 로그캣을 잘 뒤져봐야한다.
```

<p>

## APK업데이트 적용시 문제.
### APP다운로드까지는 성공했으나, 설치가 되지 않음.
>모피어스 위키에 있는 방식을 따라했으나, 문제가 해결되지 않는 경우에 진행하도록 한다.<br>

```xml
// M.plugin('ex-install') 호출까지만 진행되는 경우.

1. 'ex-install'을 호출하는 부분을 찾는다. (큰 변경이 없으면, ExtendWNInterface.java 에 구현되어 있다.)
2. 아마 try-catch로 묶여있지 않을 것이다. 이 경우, Exception이 발생해도 Native가 꿀꺽해버린다.
   의심이 되는 해당부분을 try-catch로 묶고 프로세스를 다시 진행한다.

3. 의심이 확신이 된다면, Logcat상에 Exception이 찍혀있을 것이다. 
   Logcat에 java.lang.NullPointException : Attempt to invoke virtaul method 'android.content.res.XmlResourceParser android.content.pm.ProviderInfo.loadXmlMetaData...

   로 시작되는 오류가 찍혀있으면 4를 진행한다.

4. Asis를 참고해 진행한다면 그걸 참고하고, 아니어도 아래를 보면 된다.
   현재 오류는 AndroidManifest.xml에 provider가 미등록 되어있고, provider에 해당하는 Java Class 파일이 없어서 생기는 문제다.
   해당 줄을 살펴보면 FileProvider.getUriForFile에서 Exception이 발생했을 것이다.

   그 위에 String타입으로 정의된 provider명을 확인한다.

4.1. AndroidManifest.xml
     정의된 provider가 있는지 체크한다. (없겠지만)

     없으면, 아래와 같이 정의한다.
     <provider 
      android.name="implementation.TESTFileProvider" //==> 모피어스Pjg 패키지 구조상 implementation 하위에 정의된 Java파일 경로를 상대패키지 경로포함 넣으면 된다.
      android.authorities="${applicationId}.provider.TestFileProvider" //==> build.gradle에 정의된 applicationId이다.
      android.exported="false"                                         //==> 몰라 기본, false다 
      android.grantUriPermissions="true"  // ==> Uri권한이다. 허용을 해야 getUriForFile호출이 가능하다.
        <meta-data
             android:name="android.support.FILE_PROVIDER_PATH"          //==> 참고 : https://developer.android.com/training/secure-file-sharing/setup-sharing?hl=ko
             android:resource="@xml/filePaths"      //==> Path를 정의한 xml경로 (대부분 res의 xml폴더에 존재하는 파일명을 입력하면 된다.)(filePaths.xml)
        />
      </provider>

4.2. TESTFileProvider.java
     여기는 딱히 설명할 게 없다.

     public class TESTFileProvider extends FileProvider {
          public static final String AUTHORITIES = "";
          public TESTFileProvider { 
            // 생성자다
          }
     }

5. 테스트를 진행한다.

*더 자세한 내용은 구글링이나 아래 URL을 참고한다.
URL : https://developer.android.com/training/secure-file-sharing/setup-sharing?hl=ko

```

### APP다운로드까지는 성공했으나, 설치가 되지 않음-2
> 확실한 건, ApplicationId이 확실히 분리되어 있는지 체크가 필요하다. <br>
> AndroidManifest.xml에 `<provider>`태그 중, LocalFileContentProvider같이 파일을 핸들링하는 부분의<br>
> android:authorities값을 확인한다.<br>
> 일반적으로는 "@string/app_package" 같이 strings.xml에서 값을 가져오도록 작성되어있고,<br>
> strings.xml은 product/stg으로 스위칭되면 값이 변경되도록 gradle설정이 되어 있다.<br>
> product/stg의 app_package값이 동일한지 체크하고, 동일하면 구분되도록 변경한다.<br>
> product/stg 성격이 다른데, 설치하려고 하면 그런 이유로<br>
> '패키지 파싱 에러'가 발생하거나<br>
> '앱이 설치되지 않았습니다.<br>
> 란 에러가 발생할 수 있다. <br>
> <br>
> 꼭, build.gradle의 build환경에 따른 applicationId와 <br>
> strings.xml의 app_package값을 맞추도록 하자.<br>

<p>

## 라이센스가 원본과 다름니다.
> 말 그대로 APP가 예측하는 라이센스 Byte 해시값이 lic파일의 해시값과 일치하지 않아 생기는 문제이다.<br>
> 자세한 건, 아래 참고.<br>
<p>

```xml
// 라이센스 검사위치 (commonLibHandler.class)

// 1328L
// this.g_strLMD5의 값은 TEIDRU5TRO.class에서 가져온다.
// fileBytes는 mcore.mobile.lic의 바이트Arr다.
if(!this.g_strLMD5.toUpperCase().equals(MD5Util.getMD5Hash(fileBytes).toUpperCase())) {
   this.showAlertDialog(activity); // '라이센스 원본과 다름니다.' 메시지를 출력하는 함수
   return false;
}

// 1342L
// mpcn과 mppn을 이용하여 체크하는 부분. 이 부분에서 오류발생시. 
// 위와 같은 '원본아님' 에러가 발생한다.
this.g_strCN = (String) params.getParam("mpcn");
if (this.g_strCN != null && !this.g_strCN.isEmpty()) {
    this.g_strPN = (String) params.getParam("mppn");
    this.g_namespaceMask = (String) params.getParam("namespace_mask");
    this.g_strSHS = TElDRU5TRQ.Z2V0CWhz();
    if (!CommonLibUtil.checkNamespaceMask(this.g_strCN, this.g_namespaceMask, activity.getPackageName()) || !ComonLibUtil.checkMpcn(this.g_strCN, this.g_namespaceMask, this.g_strSHS)) {
        this.showAlertDialog(activity);
        return false;
    }
}


// TElDRU5TRQ.class

// 9L
// 라이센스 파일 이름인데 (this.g_strLMD5 의 값을 TElDRU5TRQ의 Z2V0TWQ1() -> bWQ1() 에서 값을 가져오는데,
// bWQ1이 Native Function이다. 즉, JNI형태이며, 이는 so파일에서 라이센스 원본 MD5Hash값을 가져옴을 의미한다.
// 라이센스 제공시, 같이 주는 so파일이 보였을 것이다.
// 이 파일도 Build.gradle 스크립트에 포함되도록 작성이 필요하다. (개발용 / 운영용 so가 각각있으므로 잘 바꿔치기 해야한다.)

private static final String[] LICENSE_FILE_NAME = new String[]{"MCore", "Morpheus", "AbleMobile"};
```

<p>

```xml
// 라이센스 파일을 체크하는 SO파일은 libMcore.so 이다.
// 제공해야하는 CPU 버젼에 맞게 모두 넣어야 한다. (32/64Bit용 so파일이 각각 존재한다.)
// 자세한 건, 솔루션 업체에게 문의할 것.
```

<p>

## 안드로이드 종료에 대한 처리
### 안드로이드 APP 비정상종료 캐치
> 참고 : https://m.blog.naver.com/yuyyulee/221771533695 <br>
> 참고 : https://hooops.tistory.com/entry/%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-UncaughtExceptionHandler%EB%B9%84%EC%A0%95%EC%83%81-%EC%A2%85%EB%A3%8C-%EB%A1%9C%EA%B7%B8%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0 <br>
> <br>
> 비정상종료는 onDestroy로 잡히지 않는다. 따로 잡는 방법이 필요하다.<br>
> 위 사이트에서는 ExceptionHandler Class를 Activity의 inner클래스로 정의하였다. <br>
> uncaught로도 잡히지않으면 강제종료시켜버리자.<br>
> 참고 : https://calvinjmkim.tistory.com/21 <br>
> <br>
> 특히, 이 문제를 일으키는 것은, MDM 같이 백그라운드로 동작하는 프로세스이다.<br>
> 해당 프로세스가 앱 종료후 끝나지 않아, 다시 앱 기동시 MDM Network Port를 물고 있어 무한기다림을 선사하는 경우가 있다.<br>
> (앱이 더이상 진행이 불가능한 상황이 생긴다는 의미.) <br>
> <br>
> 그 외.

```xml
// 본인이 개발한 앱이 비정상종료 상황이나.
// 모든 프로세스를 다 죽이도록 처리하였더라도.
// 다른 앱에서 그런 처리가 되어있지않으면, 본인이 개발한 앱이 오동작 할 수 있다.
//
// 대표적으로, OneGuard(MDM)을 적용한 두 앱이 존재하는데,
// 기존 앱이 비정상종료시 OneGuard.release()가 정상적으로 호출되지 않거나, 처리되지 않았으면.
// (Static이라서 해당 프로세스가 Port를 Listening중이라면)
// 
// 본인이 개발한 앱에서 OneGuard(MDM) 실행시, 기존 앱에서 물고 있는 앱의 OneGuard Process로 인해 
// 더 이상 진행하지 못하는 경우가 있다.
// 이 경우, 기존 앱을 정상종료하니 해결되는걸로 보아, 기존 앱의 비정상종료나 onDestroy시 프로세스가 완전 죽도록
// 처리가 필요하다.
//

```

### 안드로이드 앱을 TaskList에서 없애버리기
> 참고 : https://calvinjmkim.tistory.com/21 <br><br>
> 이 역시, MDM이나 앱백신과 관련된 사항이다.<br>
> Morpheus의 M.sys.exit()나 모종의 이유로 안드로이드 생명주기를 무시하고, <br>
> finish를 호출해서 App를 끝내버리는 경우가 있다. <br>
> 이러면, 개발자 의도대로 솔루션이 종료되고 최종적으로 App가 종료되는 프로세스가 아닌. <br>
> App만 종료되고 나머지는 좀비마냥 살아있는 문제가 있다.<br>
> 특히, MDM는 로그아웃 처리를 하지 않으면, '업무정책'으로 남아있어 스마트폰 사용자가<br>
> 다른 기능 사용에 있어 엄청난 클레임을 걸어온다!!<br>
> <br>
> 아래는 조치방법이다.<br>

```java
// 실제로 테스트 하니, taskList에서도 사라진다.
// M.sys.exit(); 으로 호출시에도 taskList에 남아있으면,
// 아래 함수를 @JavascriptInterface로 설정하여 WebView에서 호출하도록 한다.

public class CallMethod {
    ...

    public void removeAppInTaskForever(){
        Log.i(DEBUG_TAG,"removeAppInTaskForever call");

        // 테스크로 이동시키고, 테스크 목록에서 지우며, 야애 process를 종료(system.exit(0))
        // 시켜버린다.
        moveTaskToBack(true);
        finishAndRemoveTask();
        System.exit(0);
    }

    ...
}

// JS등록
private void addJsInf(){
    // 모피어스 MainActivity에 정의된 함수이고
    // 일반적인 Android에서는 WebView를 띄우기 위해 xml부터 따로 정의가 필요하다.
    // 참고 : https://jerryjerryjerry.tistory.com/72
    WebView view = super.getCurrentMPWebView();

    // sington으로 설계했으면, 해당 Activity의 context를 getInstance에 넘겨준다.
    view.addJavascriptInterface(CallMethod.getInstance(this),"callMethod");
    
    // 끝. 이제 WebView에서 종료함수를 적절하게 호출하면 된다.
}

```
> Javasciprt에서 호출하는 방법.

```javascript
function exitAppForever() {
    callMethod.removeAppInTaskForever();
}


```

> 추가로, System.exit()의 기능<br><br>

> 참고 : https://coding-factory.tistory.com/526 (System.exit의미)<br>
> 참고 : https://stackoverrun.com/ko/q/4986889 <br><br>

> 현재 프로세스의 JVM을 종료하는 것이다.<br>
> 안드로이드 역시, JVM위에서 동작하는 녀석이므로<br>
> System.exit(0) 호출 시, 프로세스가 죽는다. (taskList에서도 사라진다.)<br>
> 다만, 더 정확한 내용을 알기위해 `참고`를 기술해둔다.<br><br>

> stackoverrun에는 각 답변에서 finish와 System.exit에 대한 차이를 기술하고 있다.<br>
> finish는 해당 액티비티를 날려버리고, System.exit(0)은 프로그램의 VM을 날려버린다.<br>
> 라고 기술하고 있다. 더 있는데, 나중에 읽어봐라.<br>

<p>


## File Open시, 파일을 열 수 없습니다.
> 참고 : https://stackoverrun.com/ko/q/11853397 <br>
> <br>
> Uri Class에 File Path를 삽입/생성하고,<br>
> Intent를 생성하여 startActivity시<br>
> `파일을 열 수 없습니다.` 라는 에러가 발생할 때, 조치방법이다.<br>
> <br>
> 해당내용 적용시, `APK업데이트 적용시 문제.` 항목과 같이보면 좋다.<br>
> (거기에, FileProvider 설정 방법이 기술되어 있다.)<br>

```java
// 파일을 열 수 없습니다. 와 함께
// 파일을 외부 저장소에 저장 후, 열어보라는 세부메시지가 있다.
// 그 의미는 현재APP가 URI를 통한 파일 접근 권한이 없음을 의미한다.
//
// Intent 생성부분에 FLAG_GRANT_READ_URI_PERMISSION 을 추가하면 된다.
//
// 아래는 예시.

private Activity getCurrentActivity() {
    return this; // 현재Activity라면 this고 다른 액티비티라면 그 액티비티의 주소를 넘기면 된다.
}
private void excuteFile(String target_path)throws Exception {
    Activity callerObject = getCurrentActivity();
    Uri uri = this.getUriFromPath(target_path);
    Intent intent = new Intent("android.intent.action.VIEW");
    intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
    intent.setFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION); //==> 다른거 다 필요없고, 이 점이 핵심이다. Intent를 통해 파일 실행시킬때 해당 옵션이 들어가야한다.
    String mime_type = getMimeType(target_path);
    Log.d("FilePlugin", "mime_type : " + mime_type);
    intent.setDataAndType(uri, mime_type);
    try {
        callerObject.startActivity(intent);
    } catch (ActivityNotFoundException e) {
        Log.e("EXCUTE_FILE_TAG", "ERROR : ", e);
    }
}
/**
* Uri 생성 (안드로이드 버전마다 생성 방식이 다르다.)
* 24 이상부터는 FileProvider와 함께 Uri생성
*/
private Uri getUriFromPath(String path) {
    Activity callerObject = getCurrentActivity();
    File externalFile = new File(path);
    Log.d("FilePlugin", "externalFile.getAbsolutePath() : " + externalFile.getAbsolutePath());
    Uri external;
    int targetSdkVersion = callerObject
        .getApplicationContext()
        .getApplicationInfo()
        .targetSdkVersion;
    if (targetSdkVersion >= Build.VERSION_CODES.N && Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
        String authoritiesFileProvider = callerObject.getPackageName() + callerObject.getString(R.string.apkUpdateProvider);
        external = FileProvider.getUriForFile(callerObject.getApplicationContext(), authoritiesFileProvider, externalFile);
    } else {
        external = Uri.fromFile(externalFile);
    }
    return external;
}
```

<p>

## Activity에서 AsyncTask구현

> 참고 : http://webs.co.kr/index.php?document_srl=3314894&mid=http <br>
> 참고 : https://lovemewithoutall.github.io/it/networkOnMainThreadException/ <br>
> <br>

Native에서 API호출을 통해 서버와 통신하려는데,   
Exception이 발생했다.   
<br>
**NetworkOnMainThreadException**   
<br>

Network통신은 JavascriptInterface으로 설정해 webview에서도 호출하곤 했었는데,   
Activity내에서 호출하려니, Exception이 발생한 것이었다.   
찾아보니, Activity에서 호출 시, MainThread에 실린다.   
그런데, API호출로 인해 block이 되면, MainThread를 멈추는 대신에 그놈을 죽여버리는 듯 하다.   
여튼, 자세한 해결법은 위의 참고를 보면 되고,   
내가 작성한 코드는 아래 적어놓는다.   

```java

/**
 * BaseActivity (예시)
 */
public class BaseActivity extends MainActivity{
    
    private boolean passXAS;

    @Override
    public void onCreate(Bundle savedInstanceState){
        ...

        BaseActivityAsyncTask baseActivityAsyncTask = new BaseActivityAsyncTask();
        baseActivityAsyncTask.execute();

        ...        
    }

    private void checkMDM(){
        // XAS를 검사하지 않음.
        if(passXAS){
            getCurrentWebview().loadUrl("javascript:appshieldVerifySuccess('PASS_XAS')");
            return;
        }

        // process진행후, XAS검사 성공시 호출.
        ...
        getCurrentWebview().loadUrl("javascript:appshieldVerifySuccess('RELEASE')");
        ...
    }



    public class BaseActivityAsyncTask extends AsyncTask<Void, Void, Object> {
        private final AbstractActivity activity;

        public BaseActivityAsyncTask(AbstractActivity activity){
            this.activity = activity;
        }

        // background에서 작업진행함.
        @Override
        protected Object doInBackground(Void... voids){
            PropertyService propertyService = PropertyService.getInstance(activity);

            // passXas값 가져오기
            // propertyService는 API를 통해 서버와 Http.post통신을 진행한다.
            // 진행후, 값은 getPropertyValue를 통해 반환한다.
            String passXASStr = propertyService.getPropertyValue(KEY_PASS_XAS);
            passXAS = ("true".equalsIgnoreCase(passXASStr) ? true : false); // boolean parser를 써도 된다.

            return null;
        }

        // background에서 작업 끝나고 후처리
        @Override
        protected void onPostExecute(Object s){
            super.onPostExecute(s);
            Log.d(DEBUG_TAG, "onPostExecute call");

            if(isMdmEnable){
                checkMDM();
            }
        }
    }
}
```