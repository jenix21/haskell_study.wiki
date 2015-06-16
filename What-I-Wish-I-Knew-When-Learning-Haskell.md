# Basics
## cabal
빌드 시스템 + 패키지 매니저
```bash
# parsec 설치하기
$ cabal install parsec           # latest version
$ cabal install parsec==3.1.5    # exact version
```

```bash
# 패키지 빌드하기
$ cabal get parsec    # fetch source
$ cd parsec-3.1.5

$ cabal configure
$ cabal build
$ cabal install
```

```bash
# 패키지 인덱스 업데이트
$ cabal update
```

```bash
# 새로운 프로젝트 시작
$ cabal init
$ cabal configure
```
configure 옵션을 주면 새로운 프로젝트를 위한 `.cabal`이 생성됨.

최근에 Sandboxes ( in cabal > 1.18 ) 라는 기능이 추가되었음.
* python 의 virtualenv 처럼 global package index 로 부터 독립된 프로젝트 레벨의 패키지 환경 제공.
* 프로젝트 루트의 `./.cabal-sandbox` 에 저장.

```bash
$ cabal sandbox init # sandbox 생성
$ cabal sandbox delete # 삭제
```

프로젝트의 작업 디렉토리에서 sandbox 가 설정된 상태에서 cabal 명령을 실행하면 local package index 만 변경된다.

```bash
# cabal file 로 부터 sandbox 에 dependencies 설치하기
$ cabal install --only-dependencies
# -j 옵션으로 병렬빌드
$ cabal install -j4 --only-dependencies
```

cabal file 을 보면 패키지가 제공하는 두 개의 엔트리 포인트가 있음 - `library`, `executable`
* excutable : 여러개 정의 가능.
  * main-is : main 함수를 정의하고 있는 main 모듈 명시.
  * Test-Suite : cabal 에서 호출되는 단위 테스트 인터페이스.
* library : 하나만 정의 가능.
  * exposed-modules : 패키지 설치시 어떤 모듈이 public 인지 명시.

```cabal
name:               mylibrary
version:            0.1
cabal-version:      >= 1.10
author:             Paul Atreides 
license:            MIT
license-file:       LICENSE
synopsis:           The code must flow.
category:           Math
tested-with:        GHC
build-type:         Simple
  
library                    
    exposed-modules:
      Library.ExampleModule1
      Library.ExampleModule2

    build-depends: 
      base >= 4 && < 5

    default-language: Haskell2010

    ghc-options: -O2 -Wall -fwarn-tabs

executable "example"
    build-depends: 
        base >= 4 && < 5,
        mylibrary == 0.1
    default-language: Haskell2010
    main-is: Main.hs    

Test-Suite test
  type: exitcode-stdio-1.0
  main-is: Test.hs
  default-language: Haskell2010
  build-depends:
      base >= 4 && < 5,
      mylibrary == 0.1
```

cabal sandbox 환경에서 executable 실행.
```bash
$ cabal run
$ cabal run <name>
```
GHCi 을 실행하면서, cabal sandbox 환경에 설치된 라이브러리들을 함께 로딩함.
(현재 sandox 의 라이브러리들을 GHCi에서 쓸 경우)
```bash
$ cabal repl
$ cabal repl <name>
```
`<name>` metavariable 은 카발 파일에 선언된 실행파일이나 라이브러리 이름이며,
명확하게 `exe:<name>` 혹은 `lib:<name>` 와 같이 prefix 를 붙일 수 있다.

build 명령으로 `./dist/build` 에 패키지를 빌드 할 수 있음.
```bash
$ cabal build 
```

테스트를 돌리기 위해선 패키지가 `--enable-tests` 로 재설정되어야 하고, `Test-Suite`의 `build-depends`가 설치되어 있어야 한다.

```bash
$ cabal install --only-dependencies --enable-tests
$ cabal configure --enable-tests
$ cabal test
$ cabal test <name>
```

sandbox 를 위해 설정된 GHC 환경 변수를 사용하는 shell 명령어를 실행.
```bash
$ cabal exec 
$ cabal exec sh # launch a shell with GHC sandbox path set.
```

로컬 프로젝트를 위해 haddock documentation 을 빌드할 수 있다. `./dist` 에 생성된다.
```bash
$ cabal haddock
```

로컬 프로젝트의 라이브러리를 sandbox 로 보내고 싶을 때, `add-source` 명령어 사용.
```bash
$ cabal sandbox add-source /path/to/project
```

현재 sandbox 의 패키지 상태를 저장할 수 있음.
```bash
$ cabal freeze // cabal.config 생성
$ cat cabal.config
constraints: mtl ==2.2.1,
             text ==1.1.1.3,
             transformers ==0.4.1.0
```

`cabal repl` 이나 `cabal run` 도 유용하지만, 쉘에서 수동으로 실행하고 싶은 경우.

현재 디렉토리에서 패키지 데이터베이스를 찾고, 적절한 플래그로 실행함.
```bash
alias ghc-sandbox="ghc -no-user-package-db -package-db .cabal-sandbox/*-packages.conf.d"
alias ghci-sandbox="ghci -no-user-package-db -package-db .cabal-sandbox/*-packages.conf.d"
alias runhaskell-sandbox="runhaskell -no-user-package-db -package-db .cabal-sandbox/*-packages.conf.d"
```


[What I Wish I Knew When Learning Haskell](http://dev.stephendiehl.com/hask/)