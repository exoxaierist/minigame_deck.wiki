오브젝트 레퍼런스, 게임 전역 이벤트 대리자, 변수 등 담아둠

# 매니저 레퍼런스
### assets
> AssetCollector 레퍼런스, 게임 에셋을 스크립트에서 참조해야할 경우 AssetCollector에 해당 항목 추가 후 Assets/AssetCollector.asset 파일에 넣어두면 해당 레퍼런스를 통해 참조할 수 있다

### uiNavManager
> ui를 키 입력으로 이동할 수 있게 현재 선택된 버튼, 화면에 있는 버튼등을 관리

### roundManager
> 현재 몇대몇인지, 몇라운드인지 관리

### turnManager
> 양쪽 플레이어가 행동을 했는지, 혹은 안했는지 각 플레이어의 한 행동(턴)을 관리

### shopManager
> 상점을 여닫는걸 관리

### unitManager
> 유닛끼리의 참조와 관계등을 관리

### uiParent
> 프리펩이나 게임오브젝트를 생성후 Canvas에 자식으로 넣고 싶을때 uiParent에 자식으로 넣으면 됨



# 이벤트
P1, P2가 나뉘는건 Px로 표기

### OnPxWin 
> 해당 플레이어가 '라운드'에서 승리했을경우 발동

### OnRoundStart
> 라운드가 새로 시작했을경우 발동

### OnShopOpen
> 상점 열렸을때 발동

### OnShopClose
> 상점 닫혔을때 발동

### OnPxCoinChange
> 해당 플레이어 재화량이 바꼈을때 발동 (재화표시 ui에서 사용)

### OnTurnStart
> 턴이 새로 시작했을경우 발동

### OnPxNoInput
> 해당 플레이어가 턴동안 아무 행동도 안했을 경우 발동

### OnPxUp
> 해당 플레이어 위로 이동시 발동
### OnPxDown
> 해당 플레이어 아래로 이동시 발동
### OnPxRight
> 해당 플레이어 오른쪽 이동시 발동
### OnPxLeft
> 해당 플레이어 왼쪽 이동시 발동
### OnPxSelect
> 해당 플레이어 선택키 (흔히 A키, 게임에선 공격키?) 누를시 발동
### OnPxAny
> 해당 플레이어 아무 키나 눌렀을 경우 발동 (아직 애매)



















