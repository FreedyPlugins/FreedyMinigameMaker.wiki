# 프리디미니게임메이커 자습서

## 개요
미니게임을 보다 쉽게 만들 수 있도록 도와주는 플러그인.
당신의 아이디어로 많은 것을 가능케 합니다. 
다양한 미니게임을 만들 수 있습니다. 스플리프, PVP, PVE 등등 
각 미니게임 이벤트(참여, 시작, 종료 반복 등등)들을 이용하여 미니게임 명령어들을 실행시킴으로써 미니게임이 돌아갑니다. 
미니게임 명령어에는 텔레포트, 인벤토리메뉴, 타이틀, 메세지, 지연되는 명령어 등이 있습니다. 
걱정마세요, 이 플러그인이 모든 것을 도와드릴 겁니다. 예시 구문을 한번 볼까요? 이것은 저의 config.yml 입니다.
````yaml
    conStartCmd:
    - fut {player} setData topic {random(전구, 지우개, 연필, 시계, 식물, 강아지, 고양이, 침대, 창문, 아침햇살, 피아노)}
    - fut {player} sendTitle game 20 60 20 주제는 {data(topic)} 입니다
```

## 미니게임을 설정하는 명령어들





### 미니게임 생성하는 방법:

`/fmg create <게임이름> <최대인원> <시작인원> <시작대기초> <종료대기초>`



### 미니게임 삭제하는 방법:

`/fmg remove <게임이름>`



### 미니게임 참여하는 방법:

`/fmg join <게임이름> [플레이어]`



### 미니게임 퇴장하는 방법:

`/fmg quit`



### 미니게임 목록 보는 방법:

`/fmg list`

### config.yml 리로드하는 방법:
`/fmg reload`


### 모든 플레이어들의 미니게임 대기 위치를 설정하는 방법
`/fmg set <게임이름> wait`



### 모든 플레이어들의 미니게임 시작 위치를 설정하는 방법

`/fmg set <게임이름> start`



### 레드팀의 플레이어들의 미니게임 시작 위치를 설정하는 방법

`/fmg set <게임이름> start red`



### 블루팀의 플레이어들의 미니게임 시작 위치를 설정하는 방법

`/fmg set <게임이름> start blue`



### 미니게임의 종료 위치를 설정하는 방법:

`/fmg set <게임이름> end`



### 미니게임의 종류를 설정하는 방법:

`/fmg set <게임이름> gameType <hideAndSeek|zombieMode>`



### 미니게임의 팀 시스템 도입 여부를 설정하는 방법:

`/fmg set <게임이름> teamMode <true|false>`



### 시작할 때 모든 플레이어들의 최대 생명력을 설정하는 방법:

`/fmg set <게임이름>  maxHealth <체력>`



### 시작할 때 블루팀의 플레이어들의 최대 생명력을 설정하는 방법:

`/fmg set <게임이름> maxHealth <체력> blue`



### 시작할 때 레드팀의 플레이어들의 최대 생명력을 설정하는 방법:

`/fmg set <게임이름> maxHealth <체력> red`



### 미니게임 종료 타이머의 양을 플레이 중인 플레이어 인원에 비례하여 설정하는 방법:

`/fmg set <게임이름> timePerPlayer <플레이어수의비례한죵료타이머배수>`



### 미니게임이 시작할 때 콘솔에서 실행할 명령어를 추가하는 방법:

`/fmg set <게임이름> addCmd start <명령줄>`

참고: `<명령줄> 입력란에는 공백을 {spc}으로 넣으세요`



### 플레이어가 미니게임에서 나갈 때 콘솔에서 실행할 명령어를 추가하는 방법:

`/fmg set <게임이름> addCmd quit <명령줄>`

참고: `<명령줄> 입력란에는 공백을 {spc}으로 넣으세요`


### 미니게임중 나타는 메새지를 수정하는 방법:

`/fmg set <게임이름> msg <join|quit|start|end|noWinnerEndMsg|redWinEnd|blueWinEnd|beZombie|startTimer|endTimer> <메새지>`



## 미니게임 제작하는 예시

### 좀비서바이벌  제작 방법:

`/fmg create <게임이름> <최대인원> <시작인원> <시작대기초> <종료대기초>`

`/fmg set <게임이름> gameType zombieMode`

`/fmg set <게임이름> maxHealth <체력> red`

`/fmg set <게임이름> teamMode false`

미니게임이 끝날 때 이동 될 장소에서 `/fmg set <게임이름> end`

`/fmg set <게임이름> addCmd start <무기주는명령어>`

`/fmg set <게임이름> addCmd quit <인벤토리삭제하는명령어>`
