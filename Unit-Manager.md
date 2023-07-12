유닛과의 참조 관계 등을 담음

# 인스펙터
Instance
> 유닛 매니저의 싱글톤의 Instance

P1UnitList
> Player1의 필드에 있는 유닛들을 담은 리스트

P2UnitList
> Player2의 필드에 있는 유닛들을 담은 리스트

~AllUnitList~
> 만들어진 모든 유닛들의 리스트, 현재는 사용하지 않음

P1AllyCountPerUnit
> P1UnitList에 있는 유닛(인덱스)에 대해서 근처에 있는 아군이 몇명인지 담아두는 리스트, 담아두는 형식은 int

P2AllyCountPerUnit
> P2UnitList에 있는 유닛(인덱스)에 대해서 근처에 있는 아군이 몇명인지 담아두는 리스트, 담아두는 형식은 int

P1EnemyCountPerUnit
> P1UnitList에 있는 유닛(인덱스)에 대해서 근처에 있는 적군이 몇명인지 담아두는 리스트, 담아두는 형식은 int

P2EnemyCountPerUnit
> P2UnitList에 있는 유닛(인덱스)에 대해서 근처에 있는 적군이 몇명인지 담아두는 리스트, 담아두는 형식은 int

# 이벤트
OnP1Death
>

OnP2Death
> 

# 함수
AddToP1Units
> P1UnitList에 유닛 추가, 인수값은 UnitBase

AddToP2Units
> P2UnitList에 유닛 추가, 인수값은 UnitBase

ResetAllUnits
> 모든 유닛 hp, 및 상태 초기화(미구현 상태)

ReviveUnits
> 인수로 UnitBase의 리스트로 받아서 해당 Unit들의 Hp의 컴포넌트를 찾아 초기화 해주는 함수

CheckP1Win
> p1 이겼는지 확인, p2유닛 죽을때마다 발동, 인수값은 UnitBase

CheckP2Win
> p2 이겼는지 확인, p1유닛 죽을때마다 발동, 인수값은 UnitBase

GetCloseAllies
> 가까운 아군들을 List<UnitBase>형식으로 반환해주는 함수, 인수값은 유닛의 index와 유닛의 소유자 Player

GetClosestAlly
> 가장 가까운 아군 하나를 UnitBase 형식으로 반환해주는 함수, 여럿 있다면 인덱스가 제일 작은 유닛이 선택, 인수값은 유닛의 index와 유닛의 소유자 Player

GetFarthestAlly
> 가장 먼 아군 하나를 UnitBase 형식으로 반환해주는 함수, 여럿 있다면 인덱스가 제일 작은 유닛이 선택, 인수값은 유닛의 index와 유닛의 소유자 Player

GetCloseEnemies
> 가까운 적군들을 List<UnitBase>형식으로 반환해주는 함수, 인수값은 유닛의 index와 유닛의 소유자 Player

GetClosestEnemy
> 가장 가까운 적군 하나를 UnitBase 형식으로 반환해주는 함수, 여럿 있다면 인덱스가 제일 작은 유닛이 선택, 인수값은 유닛의 index와 유닛의 소유자 Player

GetFarthestEnemy
> 가장 먼 적군 하나를 UnitBase 형식으로 반환해주는 함수, 여럿 있다면 인덱스가 제일 작은 유닛이 선택, 인수값은 유닛의 index와 유닛의 소유자 Player

GetClosestUnit
> 가장 가까운 유닛 하나를 UnitBase 형식으로 반환해주는 함수, 여럿 있다면 인덱스가 제일 작은 유닛이 선택, 인수값은 유닛의 index와 유닛의 소유자 Player

GetMyIndex
> 유닛의 인덱스를 반환해주는 함수, 인수값은 해당 유닛의 UnitBase와 유닛의 소유자 Player

GetMyUnitCount
> 유닛의 주변에 있는 아군, 적군의 수 리스트(P1AllyCountPerUnit, P1EnemyCountPerUnit 등)를 반환하는 함수, 인수값은 유닛의 index와 유닛의 소유자 Player

GetRandomDeadAlly
> 죽은 랜덤한 아군을 반환해주는 함수, 단 그 위치에 적군이 있을 경우는 제외, 인수값은 유닛의 소유자 Player, return 값은 UnitBase

singletoneCheck
> UnitManager가 싱글톤인지 체크한 후 중복된다면 해당 컴포넌트를 삭제하는 함수