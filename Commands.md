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
####　권한:
#####　　- HorizonEssentials.GetItem
####　같은 효과의 명령어[Aliases]:
#####　　- /i
#####　　- /아이템
##
### /give [플레이어] [아이템코드/아이템이름] <개수> <옵션...>
####　플레이어에게 아이템을 줍니다.
####　사용 가능한 옵션은 [이곳](https://github.com/milkyway0308/Horizon-Essentials/wiki/ItemGiveOptions)에서 볼 수 있습니다.
####　권한:
#####　　- HorizonEssentials.GetItem
####　같은 효과의 명령어[Aliases]:
#####　　- /i
#####　　- /아이템
##
### /gamemode [플레이어] <0,1,2,3...>
####　게임모드를 변경합니다.
####　1.5.2까지는 0(Survival),1(Creative),2(Adventure)을 사용이 가능하며,관전자 모드가 생기는 버전부터 3이 가능합니다.
####　권한:
#####　　- HorizonEssentials.GameMode
####　같은 효과의 명령어[Aliases]:
#####　　- /gm
#####　　- /겜모
#####　　- /게임모드
##
### /gmc <플레이어>
####　게임모드를 크리에이티브로 변경합니다.
####　권한:
#####　　- HorizonEssentials.GameMode
####　같은 효과의 명령어[Aliases]:
#####　　- /크리에이티브
##
### /gms <플레이어>
####　게임모드를 서바이벌로 변경합니다.
####　권한:
#####　　- HorizonEssentials.GameMode
####　같은 효과의 명령어[Aliases]:
#####　　- /서바이벌
##
### /gma <플레이어>
####　게임모드를 서바이벌로 변경합니다.
####　권한:
#####　　- HorizonEssentials.GameMode
####　같은 효과의 명령어[Aliases]:
#####　　- /어드벤쳐
##
### /broadcast [내용]
####　서버에 공지합니다.
####　이 명령어는 칭호가 붙지 않은 상태의 내용을 띄웁니다.
####　권한:
#####　　- HorizonEssentials.Broadcast
####　같은 효과의 명령어[Aliases]:
#####　　- /알리기
##
### /suicide
####　자살합니다.
####　권한:
#####　　- HorizonEssentials.Suicide
####　같은 효과의 명령어[Aliases]:
#####　　- /자살
##
### /say [내용]
####　서버에 칭호가 붙은 내용을 공지합니다.
####　권한:
#####　　- HorizonEssentials.Say
####　같은 효과의 명령어[Aliases]:
#####　　- /공지
##
### /tp [타겟 플레이어]
####　타겟 플레이어에게로 이동합니다.
### /tp [대상 플레이어] [타겟 플레이어]
####　대상 플레이어를 타겟에게 이동시킵니다.
### /tp [x] [y] [z] <월드>
####　해당 좌표로 이동합니다.
### /tp [플레이어] [x] [y] [z] [월드]
####　플레이어를 해당 좌표로 이동시킵니다.
####　권한:
#####　　- HorizonEssentials.Teleport
####　같은 효과의 명령어[Aliases]:
#####　　- /teleport
#####　　- /텔레포트
#####　　- /tppos
##
### /slay [플레이어]
####　플레이어를 죽입니다.
####　권한:
#####　　- HorizonEssentials.Slay
####　같은 효과의 명령어[Aliases]:
#####　　- /도살
#####　　- /척살
##
### /kill [플레이어]
####　메시지를 띄우지 않고 플레이어를 죽입니다.
####　권한:
#####　　- HorizonEssentials.Kill
####　같은 효과의 명령어[Aliases]:
#####　　- /암살
#####　　- /사살
##
### /whisper [플레이어] [내용]
####　귓속말을 합니다.
####　권한:
#####　　- HorizonEssentials.Whisper
####　같은 효과의 명령어[Aliases]:
#####　　- /tell
#####　　- /w
#####　　- /msg
#####　　- /귓속말
#####　　- /t
##
### /whisper [플레이어] [내용]
####　귓속말을 합니다.
####　권한:
#####　　- HorizonEssentials.Whisper
####　같은 효과의 명령어[Aliases]:
#####　　- /tell
#####　　- /w
#####　　- /msg
#####　　- /귓속말
#####　　- /t
##
### /lag
####　서버의 상태를 봅니다.
####　권한:
#####　　- HorizonEssentials.Whisper
####　같은 효과의 명령어[Aliases]:
#####　　- /서버현황
#####　　- /serverstatus
##
### /tpa
####　텔레포트 요청을 보냅니다.
####　권한:
#####　　- HorizonEssentials.Tpask
####　같은 효과의 명령어[Aliases]:
#####　　- /텔포요청
#####　　- /텔레포트요청
#####　　- /티피요청
##
### /tpaccept <플레이어>
####　텔레포트 요청을 받습니다.
####　플레이어를 적지 않을 시,가장 마지막에 온 텔레포트 요청을 받습니다.
####　권한:
#####　　- HorizonEssentials.Tpaccept
####　같은 효과의 명령어[Aliases]:
#####　　- /요청수락
#####　　- /티피수락
#####　　- /텔레포트수락
#####　　- /tpyes
##
### /tpalist
####　자신에게 온 텔레포트 요청 목록을 봅니다.
####　권한:
#####　　- HorizonEssentials.TpaList
####　같은 효과의 명령어[Aliases]:
#####　　- /티피목록
#####　　- /요청목록
#####　　- /텔레포트목록
##
### /tpadeny <플레이어>
####　자신에게 온 텔레포트를 거절합니다.플레이어 미입력시 마지막 tp요청을 거절합니다.
####　권한:
#####　　- HorizonEssentials.TpDeny
####　같은 효과의 명령어[Aliases]:
#####　　- /티피거절
#####　　- /텔포거절
#####　　- /텔레포트거절
##
### /tpacceptall
####　자신에게 온 모든 텔레포트 요청을 수락합니다.
####　권한:
#####　　- HorizonEssentials.TpaList
####　같은 효과의 명령어[Aliases]:
#####　　- /티피전체수락
#####　　- /텔레포트전체수락
##
### /mute [플레이어] [시간]
####　플레이어의 채팅을 봉인합니다.
####　권한:
#####　　- HorizonEssentials.Mute
####　같은 효과의 명령어[Aliases]:
#####　　- /채팅봉인
#####　　- /뮤트
#####　　- /아가리
#####　　- /악아리
##
### /unmute [플레이어]
####　플레이어의 채팅을 봉인 해제합니다.
####　권한:
#####　　- HorizonEssentials.UnMute
####　같은 효과의 명령어[Aliases]:
#####　　- /채팅봉인
#####　　- /뮤트
#####　　- /아가리
#####　　- /악아리
##
### /unmute [플레이어]
####　플레이어의 채팅을 봉인 해제합니다.
####　권한:
#####　　- HorizonEssentials.UnMute
####　같은 효과의 명령어[Aliases]:
#####　　- /채팅봉인
#####　　- /뮤트
#####　　- /아가리
#####　　- /악아리
##
### /setwarp [워프이름]
####　워프를 생성합니다.
####　권한:
#####　　- HorizonEssentials.Setwarp
####　같은 효과의 명령어[Aliases]:
#####　　- /워프등록
#####　　- /워프추가
#####　　- /addwarp
##
### /warp [워프이름] <플레이어>
####　등록된 워프로 이동합니다.
####　플레이어를 미입력시,자기 자신이 이동됩니다.
####　권한:
#####　　- HorizonEssentials.Setwarp
####　같은 효과의 명령어[Aliases]:
#####　　- /워프
#####　　- /순간이동
##
### /realname [닉네임]
####　변경된 닉네임의 원래 닉네임을 봅니다.
####　권한:
#####　　- HorizonEssentials.RealName
####　같은 효과의 명령어[Aliases]:
#####　　- /진짜이름
##
### /itemdata
####　들고있는 아이템의 정보를 봅니다.
####　권한:
#####　　- HorizonEssentials.ItemData
####　같은 효과의 명령어[Aliases]:
#####　　- /아이템정보
##
### /setspawn <스폰 그룹>
####　자신의 위치에 스폰을 설정합니다.
####　만약 스폰 그룹을 입력한다면,PermissionsEX의 그룹을 기준으로 해당 그룹의 스폰이 지정됩니다.
####　권한:
#####　　- HorizonEssentials.SetSpawn
####　같은 효과의 명령어[Aliases]:
#####　　- /스폰설정
#####　　- /spawnset
##
### /money
####　이코노미 명령어입니다.
####　자세한 도움말을 원하신다면, [이곳](https://github.com/milkyway0308/Horizon-Essentials/wiki/Economy)을 클릭하세요.
####　권한:
#####　　- 기본 조회 노드 필요 없음 / 돈 보내기 노드 HorizonEssentials.EconomySend
#####　　- HorizonEssentials.Economy
####　같은 효과의 명령어[Aliases]
#####　　- /돈
#####　　- /eco
##
### /killall <엔티티>
####　월드의 모든 살아있는 엔티티를 죽입니다.
####　[엔티티 종류](https://github.com/milkyway0308/Horizon-Essentials/wiki/Entity)를 입력하면,엔티티를 선택해서 삭제가 가능합니다.**(Horizon Essentials 1.1부터 지원)**
####　권한:
#####　　- HorizonEssentials.Killall
####　같은 효과의 명령어[Aliases]
#####　　- /킬올
##
### /tpall <x> <y> <z> <월드>
####　모든 플레이어를 입력한 좌표로 텔레포트시킵니다.
####　좌표를 입력하지 않을시,자신의 위치로 모두 텔레포트시킵니다.
####　권한:
#####　　- HorizonEssentials.Tpall
####　같은 효과의 명령어[Aliases]
#####　　- /티피올
#####　　- /강제호출
##
### /warplist
####　워프 목록을 봅니다.
####　권한:
#####　　- HorizonEssentials.Lag**(개발자의 실수입니다.1.1버전에 WarpList로 수정될 예정입니다.)**
####　같은 효과의 명령어[Aliases]
#####　　- /워프목록
##
### /ignore [플레이어]
####　플레이어의 모든 채팅과 귓속말.텔레포트 요청을 무시합니다.
####　권한:
#####　　- HorizonEssentials.Ignore
####　같은 효과의 명령어[Aliases]
#####　　- /차단
##
### /unignore [플레이어]
####　플레이어의 차단을 해제합니다.
####　권한:
#####　　- HorizonEssentials.Ignore
####　같은 효과의 명령어[Aliases]
#####　　- /차단해제
##
### /ignoretpa [플레이어]
####　플레이어의 모든 채팅과 귓속말.텔레포트 요청을 무시합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreTpa
####　같은 효과의 명령어[Aliases]
#####　　- /텔레포트차단
##
### /unignoretpa [플레이어]
####　플레이어의 차단을 해제합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreTpa
####　같은 효과의 명령어[Aliases]
#####　　- /텔레포트차단해제
##
### /ignorechat [플레이어]
####　플레이어의 모든 채팅과 귓속말.텔레포트 요청을 무시합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreChat
####　같은 효과의 명령어[Aliases]
#####　　- /채팅차단
##
### /unignorechat [플레이어]
####　플레이어의 차단을 해제합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreChat
####　같은 효과의 명령어[Aliases]
#####　　- /채팅차단해제
##
### /ignorewhisper [플레이어]
####　플레이어의 귓속말을 차단합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreWhisper
####　같은 효과의 명령어[Aliases]
#####　　- /채팅차단(1.1버전에 수정됩니다.)
##
### /unignorewhisper [플레이어]
####　플레이어의 귓속말을 차단 해제합니다.
####　권한:
#####　　- HorizonEssentials.IgnoreWhisper
####　같은 효과의 명령어[Aliases]
#####　　- /귓속말차단해제(1.1버전에 수정됩니다.)
##
### /fly <플레이어> <enable/disable/활성화/비활성화>
####　플레이어의 귓속말을 차단 해제합니다.
####　권한:
#####　　- HorizonEssentials.Fly(1.0버전은 제작자의 실수로 HorizonEssentials.IgnoreFly로 적용됩니다.)
####　같은 효과의 명령어[Aliases]
#####　　- /플라이
#####　　- /비행
##
### /server [이벤트타입] [enable/disble/활성화/비활성화]
####　플레이어의 귓속말을 차단 해제합니다.
####　권한:
#####　　- HorizonEssentials.Server
####　같은 효과의 명령어[Aliases]
#####　　- /서버
#####　　- /서버컨트롤러
##
### /top
####　자신 위에 있는 가장 높은 블럭으로 이동합니다.
####　권한:
#####　　- HorizonEssentials.Top
####　같은 효과의 명령어[Aliases]
#####　　- /탑
##
### /top
####　자신 위에 있는 가장 높은 블럭으로 이동합니다.
####　권한:
#####　　- HorizonEssentials.Top
####　같은 효과의 명령어[Aliases]
#####　　- /탑
##
### /jump
####　150블럭 내의 타게팅하고 있는 블럭으로 이동합니다.
####　권한:
#####　　- HorizonEssentials.Jump
####　같은 효과의 명령어[Aliases]
#####　　- /점프
##
### /more
####　들고 있는 아이템을 64개로 만듭니다.
####　권한:
#####　　- HorizonEssentials.More
####　같은 효과의 명령어[Aliases]
#####　　- /최대스택
#####　　- /풀스택
##
### /feed <플레이어>
####　플레이어의 허기를 채웁니다.
####　플레이어를 입력하지 않을 경우,자신의 허기가 채워집니다.
####　권한:
#####　　- HorizonEssentials.Feed
#####　　- HorizonEssentials.FeedOther
#####　　- HorizonEssentials.Heal(1.0버전)
#####　　- HorizonEssentials.HealOther(1.0버전)
####　같은 효과의 명령어[Aliases]
#####　　- /허기
##
### /book
####　들고 있는 쓰여진 책을 책과 깃펜으로 바꿉니다.
####　바꿀 경우,책의 이름과 내용,설명은 유지됩니다.
####　권한:
#####　　- HorizonEssentials.Book
####　같은 효과의 명령어[Aliases]
#####　　- /unsign
#####　　- /서명지우기
##
### /tempban [플레이어] [시간]
####　플레이어를 일정 시간동안 서버에서 차단시킵니다.
####　권한:
#####　　- HorizonEssentials.TempBan
####　같은 효과의 명령어[Aliases]
#####　　- /시간밴
#####　　- /timeban
##
### /unban [플레이어]
####　플레이어의 밴을 해제합니다.
####　권한:
#####　　- HorizonEssentials.Unban
####　같은 효과의 명령어[Aliases]
#####　　- /언밴
##
### /setjail [감옥이름]
####　자신의 위치에 감옥을 설정합니다.
####　
####　권한:
#####　　- HorizonEssentials.Unban
####　같은 효과의 명령어[Aliases]
#####　　- /언밴
##
### /jail [플레이어] [감옥이름] [시간]
####　플레이어를 감옥에 가둡니다.　
####　권한:
#####　　- HorizonEssentials.CommandJail
####　같은 효과의 명령어[Aliases]
#####　　- /가두기
#####　　- /수감
##
### /jail [플레이어] [감옥이름] [시간]
####　플레이어를 감옥에 가둡니다.　
####　권한:
#####　　- HorizonEssentials.CommandJail
####　같은 효과의 명령어[Aliases]
#####　　- /가두기
#####　　- /수감
##
### /jailview <플레이어>
####　플레이어의 수감 시간을 봅니다.
####　플레이어를 적으면 자신의 수감 시간을 봅니다.
####　권한:
#####　　- HorizonEssentials.CommandViewJail
####　같은 효과의 명령어[Aliases]
#####　　- /jailtime
#####　　- /수감시간
##
### /break
####　100블럭 내의 타게팅한 블럭을 부숩니다.　
####　권한:
#####　　- HorizonEssentials.CommandBreak
####　같은 효과의 명령어[Aliases]
#####　　- /부수기
##
### /clear <플레이어> <Item-ID>
####　플레이어의 인벤토리에서 입력한 아이템 코드의 아이템을 지웁니다.
####　아이템 ID를 입력하지 않을 시 플레이어의 인벤토리를 비웁니다.
####　플레이어를 입력하지 않을 시,자신의 인벤토리를 비웁니다.
####　권한:
#####　　- HorizonEssentials.ClearInventory
####　같은 효과의 명령어[Aliases]
#####　　- /inventoryclear
#####　　- /인벤청소
#####　　- /ci
#####　　- /clearinventory
##
### /summon [몬스터] [개체수] <추가 옵션..>
### [Console] /summon [몬스터] [개체수] [플레이어] <추가 옵션..>
####　추가 옵션과 함께,몬스터를 보고있는곳에 소환합니다.
####　콘솔로 사용시,두번째 명령어가 적용됩니다.
####　추가 옵션을 입력하지 않을 시,기본적인 몬스터가 소환됩니다.
####　몬스터 추가 옵션은 [이곳](https://github.com/milkyway0308/Horizon-Essentials/wiki/Entity-Options)에서 볼수 있습니다.
####　권한:
#####　　- HorizonEssentials.CommandSummon
####　같은 효과의 명령어[Aliases]
#####　　- /mob
#####　　- /monster
#####　　- /소환
#####　　- /몹
##
### /seen [아이피/플레이어]
####　아이피로 접속한 플레이어 혹은 플레이어가 마지막으로 접속한 아이피를 확인합니다.
####　권한:
#####　　- HorizonEssentials.CommandSeen
####　같은 효과의 명령어[Aliases]
#####　　- /아이피
#####　　- /ip