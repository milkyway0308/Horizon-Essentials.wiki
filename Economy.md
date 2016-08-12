# Horizon Economy
##
## About Horizon Economy
#### 호라이즌 이코노미는 보다 간단하고,최적화된 이코노미입니다.
#### 기본적으로 Vault가 없으면 작동하지 않으며,
#### 해당 이코노미 외에 다른 이코노미가 발견될시,작동하지 않습니다.
##
### Commands
#### 호라이즌 에센셜의 이코노미 명령어는 /eco,/money,/돈입니다.
##
#### /[돈/eco/money] [view/조회] [플레이어]
####　　플레이어의 돈을 조회합니다.
##
#### /[돈/eco/money] [add/지급/추가/주기] [플레이어] [금액]
####　　플레이어에게 돈을 줍니다.
##
#### /[돈/eco/money] [remove/차감/제거/뺏기] [플레이어] [금액]
####　　플레이어의 계정에서 돈을 차감합니다.
##
#### /[돈/eco/money] [set/설정] [플레이어] [금액]
####　　플레이어의 돈을 설정합니다.
##
#### /[돈/eco/money] [reset/초기화] [플레이어]
####　　플레이어의 돈을 초기화합니다.
##
#### /[돈/eco/money] [reset/초기화] [플레이어]
####　　플레이어의 돈을 초기화합니다.
##
#### /[돈/eco/money] [보내기/send] [플레이어] [금액]
####　　플레이어에게 자신의 돈을 보냅니다.
####　　돈이 부족할 경우 보내지지 않습니다.
####　　HorizonEssentials.EconomySend퍼미션이 필요합니다.
##
### API
#### 호라이즌 이코노미는 Vault의 메소드로도 사용이 가능하지만,
#### Vault 연동을 사용하시기 싫으시거나 더 빠른 메소드 사용을 원하시는 분들을 위해
#### 자체 이코노미 API를 지원합니다.
####
#### EssentialsBase.addMoney(OfflinePlayer p,double amount)
####　　입력된 플레이어의 계정에 돈을 추가합니다.
####　　OfflinePlayer 객체는 Bukkit.getOfflinePlayers(String name) 메소드로 구할 수 있습니다.
####　　만약 해당 플레이어가 플러그인에 등록되지 않았을 경우,자동으로 플레이어의 데이터를 생성합니다.
####
#### EssentialsBase.removeMoney(OfflinePlayer p,double amount)
####　　입력된 플레이어의 계정에서 돈을 차감합니다.
####　　OfflinePlayer 객체는 Bukkit.getOfflinePlayers(String name) 메소드로 구할 수 있습니다.
####　　만약 해당 플레이어가 플러그인에 등록되지 않았을 경우,자동으로 플레이어의 데이터를 생성합니다.
####
#### EssentialsBase.setMoney(OfflinePlayer p,double amount)
####　　입력된 플레이어의 계정의 돈을 설정합니다.
####　　OfflinePlayer 객체는 Bukkit.getOfflinePlayers(String name) 메소드로 구할 수 있습니다.
####　　만약 해당 플레이어가 플러그인에 등록되지 않았을 경우,자동으로 플레이어의 데이터를 생성합니다.
####
#### EssentialsBase.getMoney(OfflinePlayer p,double amount)
####　　입력된 플레이어의 계정의 돈을 설정합니다.
####　　OfflinePlayer 객체는 Bukkit.getOfflinePlayers(String name) 메소드로 구할 수 있습니다.
####　　만약 해당 플레이어가 플러그인에 등록되지 않았을 경우,자동으로 플레이어의 데이터를 생성하며 기본 돈을 반환합니다.
####
#### EssentialsBase.hasMoney(OfflinePlayer p,double amount)
####　　입력된 플레이어의 계정에 입력된 double만큼의 돈이 있는지 반환합니다.
####　　OfflinePlayer 객체는 Bukkit.getOfflinePlayers(String name) 메소드로 구할 수 있습니다.
####　　만약 해당 플레이어가 플러그인에 등록되지 않았을 경우,자동으로 플레이어의 데이터를 생성합니다.