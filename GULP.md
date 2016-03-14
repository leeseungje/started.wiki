# Gulp?
Node의 스트림 기능으로 인해 이득을 얻는 빌드 시스템이란 의미???
development, production, testing등 다른 빌드로 빌드해 준다. 
Gulp는 이런 작업을 제대로 수행해주고 또 플러그인들을 통해 매우 확장성 있게 작업할 수 있도록 도와준다. (현재 약 980여개의 플러그인 존재)
javascript에서 minify하고 sass파일 컴파일하고 또 코드에 오류 없는지 체크하는 번거로움을 **Gulp Plugin을 작성해서 언제든 원할때 실행해 볼수 있다.**

쉽게 말해 <br>
1. 모듈을 require 받고  **var gulp = require("gulp");**<br>
2. 여러 task를 만든다.  **gulp.task("name", function() { });**<br>
3. .watch로 변화를 감지하고  **gulp.task("watch", function() { gulp.watch("*.js", ["scripts"]); });**<br>
4. default로 여러가지의 task 실행  **gulp.task("default", ["script", "gulp"]);**

참고 사이트 : <br>
* http://programmingsummaries.tistory.com/356 - 감사합니다. (--) (__)
* http://www.slideshare.net/meadunhansa/gulp-48608642 - 이것또한 감사합니다. (--) (__)
* http://wagunblog.com/wp/?p=1823 - 준극횽아 감사해요 (--) (__)

## Setting [Gulp Plugin 설치]
Gulp를 설치할려면 Node가 필요 하다.
지난스터디때 Node를 설치 하였으니 생략!

1. 빈폴더를 개설 한다.
2. Git shell및 터미널로 해당폴더로 접근 후  $ npm init 실행
3. 실행한 후 package.json이 생성 된다.
4. 그리고 $ npm install -g gulp 실행
5. $ npm install --save-dev gulp 실행  (해당실행이 끝난 후 package.json 들어가면 gulp가 설치되었다는걸 알 수 있다.)<br>
   해당 부분에서 --save 와 --save-dev 부분이 있다. 둘중 아무거나 써도 상관은 없지만  프로젝트가 커지면 디버그가 차이가 있다.<br>
   --save로 하게되면 어떤 앱에서 쓰는지 분별하기 힘들어 지지만, --save-dev를 하게 되면 각각 앱에 설치된 Plugin 분류를 한다. 
   결론적으로 보기 편함 떄문이다.
6. $ npm install --save-dev gulp-[plugin name]<br>
   다중 Plugin 설치시 **$ npm install --save-dev gulp-[plugin name] gulp-[plugin name] gulp-[plugin name]**<br>
   **※ 질문 : --save-dev가 앞에 들어 갈수도 있고 뒤에 들어갈수도 있는거 같은데 상관 없나요??** - 상관 없답니다. 하핫

## gulpfile.js
gulp에 수많은 task를 하나에 저장하는 js가 있어야 하는데
이 gulpfile.js에 전부 담아 넣는다.

## Gulp 실행
1. gulp 폴더를 하나 생성한다.
2. gulpfile.js 생성 후 
3. [해당 URL 예시 1](https://github.com/leeseungje/started/blob/master/gulp/step01/gulpfile.js) 처럼 코드를 작성 한다.
4. 터미널로 $ gulp 치고 "Hello world" 실행 되면 완성

## Gulp Plugin 용어 및 설명
참고 : [예제 url](https://github.com/leeseungje/Gulp/blob/master/gulpfile.js) - 예제 참고 : http://wagunblog.com/wp/?p=1823<br>
우선  gulp plugin을 실행하기 전에 gulpfile.js 파일을 하나 생성 한다.<br>
그 안에서 plugin 소스를 다룬다.<br>
### **var gulp = require('gulp');**
### **var gulp = require('gulp-concat');**

- gulpfile에서 사용하기 위해서는 이걸 require(요구-명령)해야 할 필요가 있다.<br>
  확실한건 이러한 Gulp Plugin을 실행시킬려면 반드시 npm으로 설치 해야 한다.<br>
  예) $ npm install --save-dev gulp gulp-concat

### gulp.task("name", function() { });
gulp 플러그인을 실행시킬려면 각각 Task를 만들어야 한다.<br>
> gulp.task("name", function() {<br>
>   // module 01<br>
> });<br>

> gulp.task("name02", function() {<br>
>   // module 02<br>
> });<br>

### .pipe();
첨에는 이해가 잘 안갔는데 쪼개서 보니 이해가 된다. 저번스터디때 파이프라인에 대해서 설명을 주셨는데
그 내용 같다.<br>
예를들어<br>
[예시 2](https://github.com/leeseungje/started/blob/master/gulp/step01/gulpfile.js) 를 보면
각 파이프별로 실행되는 것 같다.

## 각 플러그인 설명
이 부분에서 많은 플러그인이 있지만 현재 fs작업 한 부분만 설명!!
(틀렸다면 바로 말씀 주세요..ㅠㅠ)
URL : [https://github.com/leeseungje/started/blob/master/gulp/step02/gulpfile.js](https://github.com/leeseungje/started/blob/master/gulp/step02/gulpfile.js)

# 끝!!!!!