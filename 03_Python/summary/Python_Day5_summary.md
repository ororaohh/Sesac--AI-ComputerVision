# 🐍 Python Day5 — 반복문

> 반복문: 같은 일을 몇 번이든 **짧은 코드로 반복**하는 문법

## 📑 목차
1. [while](#1-while)
2. [break / continue](#2-break--continue)
3. [while True](#3-while-true)
4. [for](#4-for)
5. [range / enumerate / zip / 중첩 for](#5-range--enumerate--zip--중첩-for)
6. [컴프리헨션과 제너레이터](#6-컴프리헨션과-제너레이터)
7. [한눈에 요약](#7-한눈에-요약)

---

## 1. while

**조건이 참인 동안** 반복하고, `False`가 되면 멈춘다.

```python
while 조건:
    조건이 참인 동안 반복할 코드
```

| 3요소 | 예시 |
|---|---|
| 시작값 | `count = 1` |
| 조건 | `count <= 3` |
| 변화 | `count += 1` |

```python
count = 1
while count <= 3:
    print(f"스쿼트 {count}세트 완료")
    count += 1   # 🚨 이 줄이 없으면 무한 루프!
print("스트레칭 시작")
```

> ⛔ **무한 루프 중지**: 맨 위 Run 말고 **중단 버튼**
> (Colab: ■ 버튼 / 터미널: `Ctrl + C`)

---

## 2. break / continue

| 구분 | 의미 | 한마디 |
|---|---|---|
| `break` | 조건과 상관없이 **즉시 빠져나옴** | 거기서 반복 끝! |
| `continue` | 아래 코드를 건너뛰고 **다음 반복으로** | 이번 것만 건너뛰고 계속! |

### 2-1. break

```python
numbers = [1, 3, 5, 7, 9]
i = 0                      # i는 index의 줄임

while i < len(numbers):    # len이 5 → 인덱스 0~4
    if numbers[i] == 5:
        print("5를 찾았습니다!")
        break              # if 안에 있어야 함
    print(f"{numbers[i]}은 5가 아닙니다.")
    i += 1
```

```text
1은 5가 아닙니다.
3은 5가 아닙니다.
5를 찾았습니다!
```

> ⚠️ `break`를 `if` 밖(`while` 바로 아래)에 두면, 5인지와 상관없이 **첫 번째 반복에서 끝난다.**

**실습: 처음으로 위험 수치(≥ 6.0)가 나온 순서 찾기**

```python
k_values = [4.2, 4.8, 5.3, 6.2, 6.5, 5.9]
i = 0

while i < len(k_values):
    if k_values[i] >= 6:
        break
    i += 1   # while 안에 있어야 함

print(f"✅ 첫 위험 수치: {i + 1}번째 측정, {k_values[i]}mEq/L")
# ✅ 첫 위험 수치: 4번째 측정, 6.2mEq/L
```

> 🚨 `i += 1`을 `while` 밖으로 빼면 `i`가 계속 0이라 **무한 루프**
> 💡 (보충) 위험 수치가 하나도 없으면 `i`가 6이 되어 `IndexError`가 난다.

### 2-2. continue

**실습: "측정불가"는 건너뛰고 평균 혈당 구하기**

```python
glucose_log = [145, "측정불가", 162, 138, "측정불가", 155]
i = 0
total = 0
count = 0

while i < len(glucose_log):
    glucose = glucose_log[i]
    i += 1                      # ⭐ continue보다 위에!

    if glucose == "측정불가":
        continue

    total += glucose
    count += 1

average = total / count
print("유효 측정", count, "회, 평균 혈당", average)
# 유효 측정 4 회, 평균 혈당 150.0
```

> 🚨 `i += 1`을 `continue` 아래에 쓰면 건너뛰어져서, `i`가 1에서 멈춘 채 **무한 루프**

### 2-3. 차이 비교

<table>
<tr><th>break</th><th>continue</th></tr>
<tr><td>

```python
n = 0
while n < 5:
    n += 1
    if n == 3:
        break
    print(n)
```

</td><td>

```python
n = 0
while n < 5:
    n += 1
    if n == 3:
        continue
    print(n)
```

</td></tr>
<tr><td>출력: 1, 2</td><td>출력: 1, 2, 4, 5</td></tr>
</table>

---

## 3. while True

**일부러 쓰는 무한 루프**. 언제 끝날지 모르지만, 특정 조건이 되면 `break`로 끝낸다.

- 예: 목표 체중에 도달할 때까지 감량하다가, 도달하면 끝
- 실습 5-4: 비밀번호는 3번까지만 입력

```python
# (보충 예시) 비밀번호 3번 제한
tries = 0
while True:
    pw = input("비밀번호: ").strip()   # 앞뒤 공백 제거
    tries += 1
    if pw == "1234":
        print("로그인 성공")
        break
    if tries == 3:
        print("3회 실패")
        break
```

> 💡 `input()`의 결과는 **항상 문자열** → 숫자는 `int()`, `float()`로 변환
> 💡 `.strip()`을 붙이면 사용자가 실수로 넣은 공백을 제거할 수 있다.

---

## 4. for

목록에서 **하나씩 꺼내 담아** 반복한다. 무한 루프 걱정이 거의 없고 간단해서 많이 쓴다.

```python
for 변수 in 목록:
    반복할 코드
```

### 4-1. while ↔ for

```python
temps = [36.5, 38.2, 37.0, 38.9]   # 목록은 복수형(관습)

# while 버전
i = 0
count = 0
while i < len(temps):
    if temps[i] >= 38.0:
        count += 1
    i += 1
print("발열 환자 수:", count)      # 2

# for 버전: 인덱스 설정 없이 알아서 하나씩 꺼냄
count = 0
for temp in temps:                 # 꺼낸 값은 단수형(관습)
    if temp >= 38.0:
        count += 1
print("발열 환자 수:", count)      # 2
```

| | for | while |
|---|---|---|
| 언제 쓰나 | **반복 횟수나 대상이 정해져 있을 때** | **언제 끝날지 모를 때** (조건 만족까지) |
| 예 | 환자 명단 전체 확인, 영상 모든 픽셀, 10회 반복 | 올바른 값이 입력될 때까지, 약물 농도가 떨어질 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 (변화 코드를 빠뜨리면) |

> 🧭 **반복 횟수나 대상이 정해져 있나?** → 예: `for` / 아니요: `while`

### 4-2. 누적 패턴 4가지 (실습 5-5)

| 패턴 | 핵심 코드 | 한 줄 대안 |
|---|---|---|
| ① 합계 (실습 2번) | `total += v` | `sum()` |
| ② 조건에 맞으면 1씩 더하기 (실습 3번) | `count += 1` | |
| ③ 최댓값 | `if v > highest: highest = v` | `max()` |
| ④ 결과 모으기 | 빈 리스트에 `.append()` | |

> 📌 `sum`, `max`가 안 되는 상황도 있으니 **for 구조를 잘 알아두기**

**실습 팁**

```python
text += s + "  "          # (4) 공백 넣는 법
gc in ["G", "C"]          # (5) gc == "G" or gc == "C" 를 간단히
```

### 4-3. 자료형별 for

- **리스트**는 값을 하나씩, **문자열**은 한 글자씩 꺼낸다.

```python
# 튜플이 담긴 리스트: 꺼내면서 바로 언패킹
for name, temp in tem_records:
    ...

# 딕셔너리: 키만
for key in patients:
    ...

# 딕셔너리: 키와 값 함께 (.items() 필요!)
for key, value in patients.items():
    ...
```

```python
# 실습 (6): append를 해야 값이 각각 담김
pulse_pressures.append(sbp - dbp)
```

### 4-4. 이터러블(iterable)

**값을 하나씩 차례대로 꺼내 줄 수 있는 객체** (`for ... in` 뒤에 올 수 있는 것)

| 이터러블 ⭕ | 이터러블 ❌ |
|---|---|
| 리스트, 튜플, 문자열(한 글자씩), 딕셔너리, 집합(순서 없음), `range` | `int`, `float`, `bool` (값이 하나뿐) |

```python
for i in 5:        # TypeError: 'int' object is not iterable
    print(i)

for i in range(5): # 0~4
    print(i)
```

### 4-5. for에서 break, continue

`while`과 똑같이 동작한다.

```python
temps = [36.8, 37.2, -1, 38.3, 38.9]

for i, temp in enumerate(temps):
    if temp < 0:
        continue          # 측정 오류는 건너뛰기
    if temp >= 38.0:
        print(f"{i + 1}번째 측정에서 첫 발열: {temp}℃")
        break             # 처음 찾으면 멈추기
# 4번째 측정에서 첫 발열: 38.3℃
```

---

## 5. range / enumerate / zip / 중첩 for

### 5-1. range()

| 형태 | 예 | 결과 |
|---|---|---|
| `range(끝)` | `range(5)` | 0, 1, 2, 3, 4 |
| `range(시작, 끝)` | `range(2, 4)` | 2, 3 |
| `range(시작, 끝, 간격)` | `range(1, 10, 2)` | 1, 3, 5, 7, 9 |

> ⭐ **끝은 미포함** (슬라이싱과 동일)

```python
# 실습 5-6
days.append(f"{day}일차")
check_times.append(f"{hour}시간")
```

### 5-2. enumerate()

반복 가능한 자료형의 **값과 인덱스**를 함께 가져온다. 값의 순서와 위치를 확인할 때 쓴다.

```python
patients = ["김철수", "이영희", "박민수"]

for i, name in enumerate(patients):
    print(f"{i}번: {name}")          # 0번부터
# 실행 결과
# 0번: 김철수
# 1번: 이영희
# 2번: 박민수

for no, name in enumerate(patients, start=1):
    print(f"{no}번: {name}")         # 1번부터
```

### 5-3. zip()

**여러 목록을 짝지어** 함께 반복한다.

```python
names = ["김철수", "이영희", "박민수"]
temps = [38.2, 36.9, 37.8]

for name, temp in zip(names, temps):
    print(f"{name}: {temp}℃")
```

### 5-4. 중첩 for (구구단)

바깥 `for` **한 번마다** 안쪽 `for` **전체**가 반복된다.

```python
for dan in range(2, 4):          # 2단, 3단
    for num in range(1, 10):
        print(f"{dan} * {num} = {dan * num}")
    print()                      # 2단→3단 사이 한 줄 띄우기 (없으면 붙어서 나옴)
```

---

## 6. 컴프리헨션과 제너레이터

### 6-1. 리스트 컴프리헨션

`for`문으로 리스트를 만드는 과정을 **한 줄로**: `[계산식 for 변수 in 목록 if 조건]`

```python
# 일반 for문
numbers = []
for num in range(1, 11):
    numbers.append(num)

# 리스트 컴프리헨션
numbers = [num for num in range(1, 11)]

# 조건 붙이기
fevers = [temp for temp in temps if temp >= 38.0]
```

> 👀 읽을 때는 **`for x in a`부터** 찾기 ("a에서 x를 뽑아올 건데~")

| 목적 | 모양 |
|---|---|
| 모든 값 변환 | `[x * 2 for x in a]` |
| 조건에 맞는 값만 | `[x for x in a if x > 0]` |
| 조건에 맞는 값만 변환 | `[x * 2 for x in a if x > 0]` |
| 조건에 따라 다르게 변환 | `[x if x > 0 else 0 for x in a]` |
| 문자열 정리 (공백 제거 + 소문자) | `[s.strip().lower() for s in names]` |

> ⚠️ `else`가 붙으면 `if`문이 **for 앞으로** 간다.

**실습**

```python
# 확장자가 .dcm인 파일만 고르기 (files는 파일명 목록)
dcm_files = [f for f in files if f.endswith(".dcm")]

# 픽셀 한 행을 0~1로 정규화 (255로 나누기)
row = [0, 51, 102, 255]
normalized = [round(p / 255, 2) for p in row]
print("(5)", normalized)   # (5) [0.0, 0.2, 0.4, 1.0]
```

> 🤖 정규화하면 숫자가 작아져 AI가 인식하기 훨씬 쉽고 학습도 잘 된다.

### 🐍 Pythonic(파이썬다운) 코드

- 파이썬의 문법과 기능을 살려서 쓴 코드 (대표: 리스트 컴프리헨션)
- `append()`를 반복하는 4~5줄 for문 → 한 줄
- **짧은 것보다 읽기 쉬운 게 중요!** 한 줄이 화면을 넘어가면 일반 for문 쓰기

### 6-2. 집합 / 딕셔너리 컴프리헨션

괄호 모양만 바꾸면 되고, 각 자료형의 특징은 그대로다.

| 종류 | 모양 | 특징 |
|---|---|---|
| 리스트 | `[x for x in a]` | 순서 있음 |
| 집합 | `{x for x in a}` | 중복 제거 |
| 딕셔너리 | `{k: v for ...}` | 키:값 |
| 제너레이터 | `(x for x in a)` | **튜플 아님!** |

### 6-3. 제너레이터

> ❓ **튜플 컴프리헨션은 없나요?**
> `( )`로 감싸면 튜플이 아니라 **제너레이터**가 만들어진다.

- 여러 값을 한꺼번에 만들지 않고 **필요할 때마다 하나씩** 만든다.
- 한 번 꺼낸 값은 다시 꺼낼 수 없고, 모두 사용하면 반복이 끝난다.
- 튜플은 바꿀 수 없는(immutable) 자료형이라, 하나씩 담아 가며 만드는 컴프리헨션과 성격이 맞지 않는다.

---

## 7. 한눈에 요약

| 주제 | 핵심 내용 |
|---|---|
| `while` | 조건이 참인 **동안** 반복. 시작값·조건·변화 |
| `break` | 반복을 즉시 끝냄 |
| `continue` | 이번 회차만 건너뛰고 다음 반복으로 |
| 무한 루프 | 정지: ■ 버튼 / `Ctrl + C`. `while True` + `break`는 일부러 쓰는 패턴 |
| `input()` | 항상 문자열 → `int()`, `float()` |
| `for` | `for 값 in 목록:` 하나씩 꺼내 반복 |
| 대상 | 리스트, 튜플, 문자열, 딕셔너리(키 / `.items()`) 등 |
| 이터러블 | `for ... in` 뒤에 올 수 있는 객체. 숫자는 ❌ |
| `range()` | `range(시작, 끝, 간격)`, **끝 미포함** |
| 누적 패턴 | `total += v`, `count += 1`, 최댓값 갱신, `append()` |
| `enumerate()` | `for i, v in enumerate(a, start=1):` |
| `zip()` | `for name, temp in zip(names, temps):` |
| 중첩 for | 바깥 한 번마다 안쪽 전체 반복 |
| 리스트 컴프리헨션 | `[식 for x in a if 조건]` |
| 집합 / 딕셔너리 컴프리헨션 | `{x for x in a}` / `{k: v for ...}` |
| 제너레이터 | `(x for x in a)` 하나씩 만들고 한 번만 사용 |
| for vs while | 대상이 정해져 있으면 `for`, 조건 만족까지면 `while` |
