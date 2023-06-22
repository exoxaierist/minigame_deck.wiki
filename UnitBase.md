__# 유닛 짤때 주의사항 !!!

1.

상점모드에서 움직이지 않게 matchMode,

각 턴마다 정해진 행동수만 할 수 있게 turnCount

이 두 변수를 사용하여 메서드 진입 초반에 예외처리를 할것

`` if( !matchMove || turnCount <= 0 ) return; ``

_UnitSample의 Attack()이나 UnitBase의 Move()를 참고하셈_


2.

Awake를 사용한다면 base.Awake()를 불러줘야 정상작동함 !


3.
UnitBase의 ResetUnit()에 구현해야 상점시작/끝날때 리셋됨


***
# 상속받은 요소들
### GridObject로부터 상속

offset
> 그리드 칸 중심으로부터의 편차 (쓸일 없을듯)

isMoving
> 현재 움직이는 애니매이션이 실행중인지

visual
> 실체가 아닌 화면에 나타나는 비주얼 오브젝트 (이동을 시스템적으론 1프레임동안 움직이게하고 화면상에선 여러 프레임동안 부드럽게 움직이게 하기위함)

### ControlledObject로부터 상속

player
> 현재 오브젝트를 조종하는게 무슨 플레이어인지

collisionLayer
> 이동시 장애물이되는 충돌레이어 (추후 Global을 통해 받아오는것으로 바꿀예정)

matchMode
> 현재 해당 오브젝트가 전투중인지, 상점모드인지 구별 (상점에서 이동하거나 공격하지 않기 위함)

direction
>최종적으로 이동한 방향 (UnitBase에서 중복구현됨, 하나는 빼야함)

MoveUp()
> 해당 플레이어가 윗 버튼 눌렀을때 실행

MoveDown()
> 해당 플레이어가 아래 버튼 눌렀을때 실행

MoveRight()
> //

MoveLeft()
> //

UnsubscribeToInput()
> 인풋핸들러로부터 자신의 메서드 제거 (인풋 명령 받지 않게)

SubscribeToInput()
> 인풋 핸들러에 등록 (인풋명령 받게)

# 인터페이스로부터 상속

IReceiveAttack 인터페이스 상속함

ReceivePayload(AttackInfo)
> 피격을 위한 인터페이스, 타격상대는 IReceiveAttack인터페이스를 찾아 해당 메서드를 통해 AttackInfo를 전달, 해당 메서드 내에서 대미지 등 입히면 됨

# 자체 구현

hp
> 컴포넌트로 붙어있는 Hp클래스에 대한 레퍼런스

lastMoveDir
> ControlledObject에 중복구현 (하나빼야됨)

moveDistance
> 한번 이동에 움직이는 칸 수

invertMovement
> 이동방향을 입력에 반대로 가게 만드는 불린

turnCount
> 현재 턴에서 할 수 있는 행동의 수 (각 턴마다 각 플레이어가 한번씩 움직일수 있게하기위함)

ResetUnit()
> 유닛을 초기상태로 리셋, 전투종료 후 상점모드에 들어갈때 hp리셋하고 되살리는 등

OnHeal(UnitBase)
> 힐 받았을경우 발동 UnitBase는 힐받은 유닛, 이 경우엔 자기자신

OnDamage(UnitBase)
> 데미지 받았을경우 발동 이하동문

OnDeath(UnitBase)
> 사망할경우 발동 이하동문

CheckForHP()
> hp 변수에 Hp클래스에 대한 레퍼런스를 찾아오는 함수, Awake에서 불러야됨

### private 요소들

ResetTurn()
> turnCount변수를 초기화함, 각 턴이 시작할때마다 발동

Move(Vector2)
> 특정 방향으로 이동






















