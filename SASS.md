## 참조
http://sass-guidelin.es/ko/

실행전 RUBY 설치 후 
> $ gem install sass<br>
> $ gem install compass<br>

**필수!!**

## Sass (Syntext Awsome Style Sheet)

CSS를 더욱 쉽게 구조화 시키는 것 - 궁극적인 목적은 CSS 결함을 보정하는 것

### SASS & SCSS

둘은 정확히 동등한 기능을 갖고 있기 때문에 어느 것을 사용할지는 여러분에게 달렸습니다.<br>
지금 시점에서는 이것은 순전히 미관상의 문제입니다.

### 사용법

[예제 Url](https://github.com/leeseungje/started/blob/master/sass/common.scss)

* 확장자는 .scss 로 한다.
* 선택자 부모 상속으로 인한 중첩 css작업을 선택한다.
* "&" 상속자 안에 해당태그를 입력하면 상속자를 부르게 된다.
* @import "파일명.scss"; 다른 scss를 부른다. 부르는 파일명은 _파일명.scss 이다.
* .scss 에서 작성 후 source.map 에서 디버깅 후 파일명.css 로 compile 해준다.

## Compass

* scss 작업일때 사용 가능하다.
* 공통요소일때 하나의 @mixin 으로 css명을 제작 후 
* @include로 @mixin을 부르면 자동적으로 디버깅 한 후, css로 뿌려준다.

### 사용법

[Compass 예제 주소](http://compass-style.org/reference/compass/)

[mixin 예제](https://github.com/leeseungje/started/blob/master/sass/_base.scss)

## 터미널 실행

* 해당폴더 진입 후
* $ sass --watch common.scss:common.css  입력 (이렇게 입력 하면 크롬에서 scoursmap 이라는 주석 때문에 오류가 생긴다.)
* sourcemap 비활성 $ sass --watch common.scss:common.css --sourcemap=none
* 실시간으로 파일 변환 가능
* 축약 sass -w common.scss:common.css --sourcemap=none
* sass --watch --style(축약 -t) compact(nested, extended, compact 선택 가능) common.scss:common.css --sourcemap=none

## gulp.watch 실행

.watch() 를 실행시키고 괄호 안에 해당 변경된 부분을 입력 하면 실시간으로 감지하여 자동으로 변환 시켜준다.

* gulp.watch("./*.scss", ['compile-sass']); 
* 터미널로 gulp 실행하면 실시간 감지 가능!!!
* [해당URL](https://github.com/leeseungje/sass/blob/master/gulpfile.js)