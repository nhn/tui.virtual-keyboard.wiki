### 컴포넌트 필요 파일들을 로드
```html
...
<script type="text/javascript" src="jquery-1.8.3.js"></script>
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-virtual-keyboard.js"></script>
...
```

### 가상키보드 생성 코드를 작성

* 아래와 같은 옵션값이 적용 가능하다.


| 이름 | 설명 | 비고 |
|---|---|---|
| container | 컨테이너 엘리먼트 아이디 ||
| keyType | 키보드 타입 ||
| functions | 기능키 위치 모음 |각 기능키 이름을 키값으로,<br> 기능키 위치를 값으로 지정할수 있다.|
| template | 기능키 템플릿 | 각 기능키 이름을 키값으로,<br> 기능키의 템플릿을 지정할 수 있다. |
| callback | 기능키 동작 콜백 | 각 기능키에 각 기능키이름으로 각 콜백을 등록할 수 있다.|
| callback.key | 값이 입력될 때마다 호출되는 콜백 ||
| callback.getKeys | 재배열시 키목록을 새로 요청하는 콜백<br> ||
| isClickOnly | 터치이벤트를 무시하고<br> 클릭이벤트만을 사용할 것인지를 결정하는 옵션 ||

```html
<ul id="vkeyboard" class="lst_sub lst_keypad">
</ul>
```

* 위와같은 html을 구성 한 뒤 아래와 같이 컴포넌트를 생성할 수 있다.

```javascript
// 생성
var vkeyboard = new tui.component.VirtualKeyboard({
     container: 'vkeyboard', // 컨테이너 엘리먼트 아이디
     keyType: 'number', // 키보드 타입
     functions: { // 기능키 위치
         shuffle: 0,
         language: 2,
         caps: 3,
         symbol: 4,
         remove: 5,
         clear: 9,
         space: 10,
         close: 11,
         done: 20
     },
     keys: ["9", "3", "5", "1", "", "7", "0", "2", "4", "6", "8", ""], // 사용키값
     template: { // 기능키 템플릿
         key: '<li class="subcon"><span class="btn_key"><button type="button">{KEY}</button></span></li>',
         blank: '<li class="subcon"><span class="btn_key"></span></li>',
         shuffle: '<li class="subcon"><span class="btn btn_reload"><button type="button" value="shuffle">재배열</button></span></li>',
         remove: '<li class="subcon last"><span class="btn btn_del"><button type="button" value="remove"><span class="sp">삭제</span></button></span></li>'
     },
     callback: { // 기능키 동작 콜백
         key: function() { //run },          // 값이 입력될때마다 호출되는 콜백 (고정위치 키 제외)
         remove: function() { //run },
         getKeys: function() { //run }        // 재배열시 키목록을 새로 요청하는 콜백
     },
     isClickOnly: true // 터치이벤트를 무시하고 클릭이벤트를 사용할지 여부
});
```
* 위의 코드는 숫자키를 기본으로 할당하는 가상키보드를 생성한다.

### 가상키보드 적용 예제
https://nhnent.github.io/fe.component-virtual-keyboard/1.0.0/tutorial-desktop.html

### 적용시 주의사항
* 각키를 셋팅하는 getKeys가 일관적인 크기의 배열로 값을 돌려줄 수 있어야한다.
* 사용하는 기능키는 모두 functions 옵션에 그 위치를 명시해야한다.