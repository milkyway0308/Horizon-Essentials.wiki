# Horizon Essentials Command Description Page


## Official Releases

##   - Version 1.0
### /heal <플레이어> <메시지 출력 여부(true/false)> <대상 메시지 출력 여부(true/false)>
####　<플레이어>를 회복시킵니다.
####　만약 <플레이어>에 플레이어를 쓰지 않으신다면,자기 자신이 회복됩니다.
####　권한:
#####　　- HorizonEssentials.Heal
#####　　- HorizonEssentials.HealOther
####　같은 효과의 명령어[Aliases]:
#####　　- /힐
#####　　- /heals

##
### /nick <닉네임/플레이어> <닉네임>
####　대상 플레이어 혹은 자신의 닉네임을 바꿉니다.
####　만약 <플레이어>에 플레이어가 아닌 닉네임을 사용한다면,자신의 닉네임이 변경됩니다.
####　플레이어를 적을 경우에는,뒤에 오는 닉네임에 띄워쓰기가 가능합니다.
####　권한:
#####　　- HorizonEssentials.ChangeNick
#####　　- HorizonEssentials.ChangeNickOther
####　같은 효과의 명령어[Aliases]:
#####　　- /닉네임
#####　　- /nickname
##
### /motd [add/remove/list/reload]
####　서버 제목을 추가 혹은 변경됩니다.
####　추가된 서버 제목은 랜덤으로 서버 외부 이름에 설정됩니다.
####　reload를 사용할 시,파일에서 motd를 다시 불러옵니다.(기존에 있던 motd가 사라지고,파일의 motd가 불러와집니다.)
####　권한:
#####　　- HorizonEssentials.ChangeMotd
####　같은 효과의 명령어[Aliases]:
#####　　- /서버제목
##
### /item [아이템코드/아이템이름] <개수> <옵션...>
####　아이템을 지급받습니다.
####　사용 가능한 옵션은 [이곳](https://github.com/milkyway0308/Horizon-Essentials/wiki/ItemGiveOptions)에서 볼 수 있습니다.
####　reload를 사용할 시,파일에서 motd를 다시 불러옵니다.(기존에 있던 motd가 사라지고,파일의 motd가 불러와집니다.)
####　권한:
#####　　- HorizonEssentials.GetItem
####　같은 효과의 명령어[Aliases]:
#####　　- /i
#####　　- /아이템