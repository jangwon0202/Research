

```
#pragma vertex Vert  - (1)
#pragma fragment Frag  - (2)
```
(1) **정점(점의 위치와 모양)** 은 Vert에서 계산
(2) **화면에 찍힐 색**은 Frag에서 계산

# 2. 특성

**(1) `[SerializeField]`**  **SerializeField**
```
[SerializeField] private float moveSpeed = 5f;
```
- private 변수라도 Unity Inspector에서 값을 수정할 수 있도록 해주는 특성
  

# 3. 함수들

(1) `GetComponent<Rigidbody2D>()`
- 현재 스크립트가 붙어 있는 오브젝트에서 Rigidbody2D 컴포넌트를 찾아오는 함수

(2) Gizmos
- Unity 개발자가 Scene 창에서 보이지 않는 영역을 시각적으로 확인할 수 있도록 도와주는 기능
  

# 4. 멤버 접근 연산자

(1) `transform.localScale.x`
- 오브젝트의 X축 크기를 음수로 변경

(2) `SpriteRenderer.flipX`
- 스프라이트 이미지만 좌우 반전
  

# 5. 키워드

(1) ```ref```
- 함수 내부에서 전달받은 원래 변수의 값까지 변경할 수 있도록 하는 키워드
  
ex) 
```
void ChangeValue(ref int value)
{
    value = 100;
}

int number = 10;

ChangeValue(ref number);
```

# 6. 멤버
(1) **필드**
- 데이터를 직접 저장하는 변수

ex)
```
private float moveSpeed = 5f;
public int facingDirection = 1;
```


(2) **프로퍼티(속성, Property)**
- 값을 읽거나 변경하기 위한 접근 기능

```
public int FacingDirection { get; private set; } = 1;
```
- (1) **public int**
	외부에서 접근 가능한 정수형 프로퍼티
- **get**
	저장된 값을 가져오는 기능
- **private set**
	현재 클래스 내부에서만 값을 변경가능

(3) **메서드**
- 특정 동작을 수행하는 함수

# 7. 가드 절 (Guard Clause)


# 8. Mathf 함수

![[Pasted image 20261205183300.png]]

# 9. 문자열 보간 (String Interpolation)

- 문자열 보간은 문자열 내부에 변수나 표현식의 결과를 삽입하는 문법
```
string name = "Enemy";
int hp = 80;

Enemy의 체력은 80입니다. // 출력하고 싶은 문장

Debug.Log(name + "의 체력은 " + hp + "입니다."); // 일반적인 문자열 연결

Debug.Log($"{name}의 체력은 {hp}입니다."); // 문자열 보간
```

**기본 형식**
```
$"문자열 {변수 또는 표현식} 문자열"
```

**숫자 출력 형식 지정**
```
float speed = 5.123456f;

Debug.Log($"{speed:F2}");
```
F2는 소수점 아래 두자리까지 표시

# 10. 프로퍼티

**(1) 시간 프로퍼티(Time)**

![[Pasted image 20261205212038.png]]


```
nextAttackTime = Time.time + attackCooldown;

// nextAttackTime = 5f + 0.35f; (게임 시간이 5.35초가 되기 전까지 공격불가)
```

```
private int number = 10;
private int health = 100;
private int score = 80;

// 값 반환
public int Number => number;

// 연산 결과 반환
public int DoubleNumber => number * 2;

// 비교 결과 반환
public bool IsPositive => number > 0;

// 사망 여부 반환
public bool IsDead => health <= 0;

// 합격 여부 반환
public bool IsPassed => score >= 60;

// 여러 조건의 비교 결과 반환
public bool IsValid => number > 0 && number <= 100;

// 메서드의 연산 결과 반환
public int Multiply(int a, int b) => a * b;
```

# 11. 서브루틴 (Subroutine)

- **프로그램에서 특정 작업을 수행하도록 분리한 코드 단위**
  
```
private void Attack()
{
    Debug.Log("공격 시작");
    Debug.Log("데미지 적용");
    Debug.Log("공격 종료");
}
```

다른 함수에서 Attack() 함수를 호출

private void Test()
{
    Debug.Log("A");

    Attack();

    Debug.Log("B");
}

출력 결과
```
A
공격 시작
데미지 적용
공격 종료
B
```

일반적인 동기 함수 호출에서는 Attack 함수가 끝날 때 까지 Test 함수의 다음 줄이 실행되지 않음
Attack 함수를 다시 호출한다면 처음부터 다시 실행

# 12. 코루틴 ( Coroutine)

- **실행 도중 특정 위치에서 중단했다가 나중에 해당 위치부터 실행을 재개할 수 있는 루틴**
	+실행 상태를 유지한 채로 중단

![[Pasted image 20261206000918.png]]

**코루틴이 필요한 이유**

- 공격 이펙트를 0.1초 동안 표시
- 피격 후 1초 동안 무적 상태 유지
- 3초 후 보스 등장
- 회피 후 0.5초 동안 슬로 모션 적용
- 죽은 몬스터를 10초 뒤에 부활
- 일정 간격으로 투사체 발사

**기본 형식**

```
using System.Collections;
using UnityEngine;

private IEnumerator TestRoutine() 
{
    Debug.Log("작업 시작");

    yield return new WaitForSeconds(2f);

    Debug.Log("작업 종료");
}

StartCoroutine(TestRoutine());

```

**IEnumerator**
- C#에서 기본으로 제공하는 인터페이스(Interface)
- 배열이나 컬렉션 등의 요소를 순차적으로 탐색하는 열거자(Enumerator)를 표현하기 위한 기능
- 코루틴의 실행 상태를 관리하는데 사용
  
![[Pasted image 20261206001213.png]]
  
  
  **yield return**
  
```
private IEnumerator TestRoutine()
{
    Debug.Log("A");

    yield return null;

    Debug.Log("B");

    yield return null;

    Debug.Log("C");
}
```

- **yield return null**은 다음 프레임에 실행을 재개하라는 뜻

![[Pasted image 20261206001704.png]]

**yield break;**

```
private IEnumerator TestRoutine()
{
    if (isDead)
    {
        yield break;
    }

    yield return new WaitForSeconds(2f);

    Debug.Log("실행 완료");
}
```

- **yield break**는 반복자 실행을 완전히 종료하는 문법
  
![[Pasted image 20261206001819.png]]

(1) **WaitForSeconds**
```
yield return new WaitForSeconds(0.1f);
```
- 0.1초 동안 대기하는 기능
- ex) 공격 범위를 표시하거나 피격 색상을 변경하는데 사용

(2) **WaitForSecondsRealtime**

```
yield return new WaitForSecondsRealtime(0.1f);
```
- 게임의 시간 배율에 영향을 받지 않는 대기 방식
- ex) 회피나 패링 성공 시 슬로 모션


# 13. Time 클래스

- 시간과 관련된 데이터를 제공하는 클래스

![[Pasted image 20261206002326.png]]

```
Time.timeScale = 1f;   // 정상 속도

Time.timeScale = 0.5f; // 절반 속도

Time.timeScale = 0.1f; // 10분의 1 속도

Time.timeScale = 0f;   // 게임 시간 정지
```

**슬로 모션 예시(간단)**

```
private IEnumerator SlowMotion()
{
    Time.timeScale = 0.1f;

    yield return new WaitForSecondsRealtime(0.5f);

    Time.timeScale = 1f;
}
```

현실 시간으로 약 0.5초동안 슬로 모션을 적용하고 다시 정상적인 시간 흐름으로 복구.
`WaitForSeconds(0.5f)` 를 사용한다면 실제로는 약 0.5초를 기다려야함.

### ==Time.deltaTime==

(1) **deltaTime**을 사용하지 않으면
```
transform.position += Vector3.right * 5f;
```
![[Pasted image 20261206192056.png]]

FPS에 따라 이동 거리가 달라짐.

```
transform.position +=
    Vector3.right * 5f * Time.deltaTime;
```

그래서 **deltaTime** 프레임에 경과한 시간)을 곱해서 초당 이동 거리를 기준으로 계산 가능
rb.linearVelocity는 이미 초당 속도를 지정하는 프로퍼티이므로 deltaTime을 곱하면 안됨

**StartCoroutine, StopCoroutine(코루틴)**

```
using System.Collections;
using UnityEngine;

public class CoroutineExample : MonoBehaviour
{
    private void Start()
    {
        StartCoroutine(TestRoutine());
    }

    private IEnumerator TestRoutine()
    {
        Debug.Log("작업 시작");

        yield return new WaitForSeconds(2f);

        Debug.Log("작업 종료");
    }
}
```
다음과 같은 코루틴을 만들고 실행

**실행 결과**

```
작업 시작

(2초 대기)

작업 종료
```

![[Pasted image 20261206223736.png]]

**코루틴을 실행하는 메서드와 실제 작업을 수행하는 메서드를 분리**
```
public void Play()
{
    StartCoroutine(TestRoutine());
}

private IEnumerator TestRoutine() 
{
    Debug.Log("작업 시작");

    yield return new WaitForSeconds(2f);

    Debug.Log("작업 종료");
}
```

![[Pasted image 20261206232028.png]]

메서드 분리 시 코루틴의 실행 및 중단을 관리하기 편함

**코루틴 중복 실행**
```
using System.Collections;
using UnityEngine;

public class CoroutineExample : MonoBehaviour
{
    public void Play()
    {
        StartCoroutine(TestRoutine());
    }

    private IEnumerator TestRoutine()
    {
        Debug.Log("작업 시작");

        yield return new WaitForSeconds(2f);

        Debug.Log("작업 종료");
    }
}
```

Play()를 0초에 한번 호출, 1초 뒤에 한번 더 호출한다고 가정
![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system%2C%20BlinkMacSystemFont%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20sans-serif%22%20font-weight%3D%22430%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(26%2C%2028%2C%2031\)%22%20viewBox%3D%220%200%20340%20175%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cpath%20d%3D%22M65%2025%20V145%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.15%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%2265%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E0%EC%B4%88%3C%2Ftext%3E%3Cpath%20d%3D%22M150%2025%20V145%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.15%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22150%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E1%EC%B4%88%3C%2Ftext%3E%3Cpath%20d%3D%22M235%2025%20V145%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.15%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22235%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2%EC%B4%88%3C%2Ftext%3E%3Cpath%20d%3D%22M320%2025%20V145%22%20stroke%3D%22currentColor%22%20stroke-opacity%3D%22.15%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22320%22%20y%3D%2215%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E3%EC%B4%88%3C%2Ftext%3E%3Ctext%20x%3D%225%22%20y%3D%2257%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%EC%BD%94%EB%A3%A8%ED%8B%B4%201%3C%2Ftext%3E%3Crect%20x%3D%2265%22%20y%3D%2236%22%20width%3D%22170%22%20height%3D%2235%22%20rx%3D%224%22%20fill%3D%22%23578ee0%22%20fill-opacity%3D%22.22%22%20stroke%3D%22%23578ee0%22%2F%3E%3Ctext%20x%3D%22150%22%20y%3D%2257%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3E2%EC%B4%88%20%EB%8C%80%EA%B8%B0%3C%2Ftext%3E%3Ctext%20x%3D%225%22%20y%3D%22112%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%EC%BD%94%EB%A3%A8%ED%8B%B4%202%3C%2Ftext%3E%3Crect%20x%3D%22150%22%20y%3D%2291%22%20width%3D%22170%22%20height%3D%2235%22%20rx%3D%224%22%20fill%3D%22%2329976b%22%20fill-opacity%3D%22.22%22%20stroke%3D%22%2329976b%22%2F%3E%3Ctext%20x%3D%22235%22%20y%3D%22112%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%3E2%EC%B4%88%20%EB%8C%80%EA%B8%B0%3C%2Ftext%3E%3Crect%20x%3D%22150%22%20y%3D%2228%22%20width%3D%2285%22%20height%3D%22106%22%20fill%3D%22%23d59b48%22%20fill-opacity%3D%22.08%22%20stroke%3D%22%23d59b48%22%20stroke-dasharray%3D%224%203%22%2F%3E%3Ctext%20x%3D%22192.5%22%20y%3D%22155%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22%23d59b48%22%3E%EB%91%90%20%EC%BD%94%EB%A3%A8%ED%8B%B4%EC%9D%B4%20%EB%AA%A8%EB%91%90%20%EC%A1%B4%EC%9E%AC%3C%2Ftext%3E%3C%2Fsvg%3E)
![[Pasted image 20261206232427.png]]

동일한 ```TestRoutine()``` 메서드를 실행하지만 각각 독립적인 실행 상태를 가짐
그러므로 코루틴을 중단해야함

**why?**
두 코루틴이 동일한 변수에 접근하는 상황을 가정
```
private bool isActive = false;

public void Play()
{
    StartCoroutine(TestRoutine());
}

private IEnumerator TestRoutine() // isActive를 2초동안 true 상태로 유지
{
    isActive = true;

    yield return new WaitForSeconds(2f);

    isActive = false;
}
```

0초에 Play()를 호출하고 1초 뒤에 다시 호출하면 isActive 상태가 변동되므로 중단해야함

**동작 순서**

**Couritine 자료형, StopCoroutine()**


## ==예제==

```
using System.Collections;
using UnityEngine;

public class CoroutineExample : MonoBehaviour
{
    private Coroutine routine;
    private bool isActive = false;

    public void Play()
    {
        // 기존 코루틴이 존재하면 중단
        if (routine != null)
        {
            StopCoroutine(routine);
        }

        // 새로운 코루틴 실행 및 참조 저장
        routine = StartCoroutine(TestRoutine());
    }

    private IEnumerator TestRoutine()
    {
        isActive = true;

        Debug.Log("작업 시작");

        yield return new WaitForSeconds(2f);

        isActive = false;

        Debug.Log("작업 종료");

        routine = null;
    }
}
```

**결과** 
![[Pasted image 20261207005824.png]]
![[Pasted image 20261207005804.png]]

![[Pasted image 20261207005749.png]]


## ==기존 코루틴 검사==

(1) ```routine```에 기존 코루틴의 참조가 저장되어 있다면 해당 코루틴을 중단
```
if (routine != null) // 기존 코루틴의 참조가 남아있음
{
    StopCoroutine(routine); // 코루틴의 실행을 중단, 참조 변수 routine은 null으로 변경X
}
```

(2) 새로운 코루틴 실행 후 반환된 참조를 ```routine```에 저장
```
routine = StartCoroutine(TestRoutine());
```

(3) 코루틴 참조 초기화
```
routine = null; // 참조 변수는 비우지만 실행 중인 코루틴을 중단하지는 않음
```
- 코루틴이 정상적으로 종료되었으므로 참조를 제거.
- 코루틴이 종료된다해도 개발자가 선언한 변수가 자동적으로 null이 되는것은 아님

## ==코루틴 문법 정리==

![[Pasted image 20261207010142.png]]

# 14. 잡다한 기능들

(1) Interpolate
- 물리 연산 사이의 위치를 보간해서 화면에 좀 더 부드러운 움직임을 보여주는 기능
  + 물리 상태 자체를 더 자주 계산하는 것은 X, 화면에 표시되는 움직임을 부드럽게 만드는 방식
(2) **식 본문 멤버**

(1-1) **기본적인 사용 방식**

```
public int Add(int a, int b)  
{  
return a + b;  
}

이걸 하나의 표현식으로 축약

public int Add(int a, int b) => a + b;
```
- 다음처럼 =>를 사용하는 문법
  반환값이 있는 메서드에서는 => 뒤에 작성한 표현식의 결과가 반환됨
  + 별도로 return을 작성할 필요 X

(1-2) **프로퍼티에서의 사용 방식**

```
private int age = 25;

public bool IsAdult => age >= 20;

---------------------동일--------------------------------- 
public bool IsAdult
{
    get
    {
        return age >= 20; // age >= 20이면 true, age < 20이면 false
    }
}
```
이 프로퍼티는 외부에서 MaxHealth에 접근하면 내부 필드인 maxHealth의 값을 반환함.

이걸 외부클래스에서

```
public int MaxHealth => maxHealth;
```

이렇게 접근하면 

```
int hp = enemyHealth.MaxHealth;
```
maxHealth에 저장되어 있는 100이라는 숫자를 반환하고 hp에 100이 저장됨

(1-3)
```
private bool isDead = false;

if (CurrentHealth <= 0)
{
    isDead = true;
}
```
이걸

```
public bool IsDead => CurrentHealth <= 0;
```


