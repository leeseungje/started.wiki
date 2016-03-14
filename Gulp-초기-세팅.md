# 초기 세팅 방법 2016-02-28 Study

## 1. Git
1. 설치 [Git Download](https://git-scm.com/downloads)
2. Git shell 실행<br>
   shell? - 가장 핵심인 CPU를 통신하는 커널이 있는데 커널을 감싸는 Shell이 있다.
   shell에게서 받은 지시를 해석하여 하드웨어를 위한 지시어로 바꿔준다.
   즉, shell 은 커널에 전달하는 역할을 하는 **명령어 해석기**라고 말한다.
3. 받아야 하는 주소 입력 : $ git clone "깃 주소" (받아야 하는 주소가 없을 시 실행 안해도 된다.)
4. clone 폴더에 해당 주소 파일 생성 완료

## 2. Node JS
1. 설치 [NODE JS Install](https://nodejs.org/en/)
   LTS 와 Stable 이 있는데 **Stable** 이 안정화가 되어있는 버전이기 때문에 이걸 받는걸 권장 한다.
2. Git shell, 또는 터미널(window+r입력 후 > cmd 입력)실행 후 $ npm -v 실행 확인

## 3. RUBY
1. 설치 [RUBY Install](http://rubyinstaller.org/downloads/)
   본인 컴퓨터에 맞게 설치 해야 함 대부분 (x64) 이다.
   설치중 세개 체크하는 부분이 있는데 다 체크하고 설치를 해야 한다.
2. Git shell, 또는 터미널(window+r입력 후 > cmd 입력)실행 후,<br>
   $ gem install sass<br>
   $ gem install compass 입력 후 다 설치를 한다.

## 4. GULP
GULP 의 Task의 종류는 2만개 정도의 양이 있다 그 중에 우리가 한건 손톱의 때(?) 만큼 했다.

1. Git shell, 또는 터미널(window+r입력 후 > cmd 입력)실행 후 clone 된 경로로 접근 한 후,
2. $ npm install -g gulp  ( -v : version, -g : global) 설치
3. 설치 후  $ npm install 실행
   이렇게 되면 해당 폴더에 Package.json 안에 있는 모든 Plugin이 설치 된다.
4. Gulp 실행 끝!

## 기타
1. Webpack과 jspm 이둘의 공통점은 여러 js를 하나로 묶어서 뿌려주는 시스템이라는 건 같지만
   Webpack은 백 단, jspm은 프론트 단에서 갈린다.
2. git에서 올리고 싶지 않은 파일을 막아 버리는 걸 **.gitignore** 이다.
3. .idea - 깃의 히스토리
4. node_module - 노드js 설치하면 다 아 폴더에 저장된다.
5. bower_components - 특정 라이브러리를 다운 받으면 기본적으로 이 폴더에 저장이 되고 해당 라이브러리 관련 파일이 모두 다운 받아진다. (아직은 정확히 뭔진 모르겠다.)<br>
   $ npm install -g bower 입력<br>
   $ bower init 실행 후 bower.json 안에 bower_components 가 들어간걸 확인할 수 있다.
6. Gulp는 Task깔기 전 무조건 $ npm install -g gulp 먼저 실행 하고 나서 해야 한다.
   