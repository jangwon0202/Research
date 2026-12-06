
# 1. Math::Abs(A)

- A의 절댓값을 구하는 수학 함수
  

# 2. ScreenPoint::ToScreenCoordinate(_ScreenSize, clippedStart)

- **데카르트 좌표계**에 있는 점 clippedStart를 **스크린 좌표계**로 변환하는 정적 함수
- \_ScreenSize
- 
  
# 3. TestRegion
- 주어진 점이 어느 영역에 위치해 있는지 계산하고 해당 영역의 이진수 값을 반환
  
# 4. Dot 함수

# 5. 올림차순

```
std::sort(straw.begin(), straw.end(), std::greater<int>()); // 내림차순
std::sort(straw.begin(), straw.end()); // 오름차순
```

# 6. 입출력 속도 높이기

```
std::ios::sync_with_stdio(false);
// C++의 cin, cout를 C언어의 scanf, printf와 서로 맞춰서 동작하도록 함
std::cin.tie(nullptr);
// cin은 입력받기 직전 cout에 쌓인 출력을 화면에 내보내는데 그걸 꺼서 속도를 높임
```

# 7. 줄 넘김

```
std::cout << answer << '\n'; // 일반적인 줄넘김
std::cout << answer << std::endl;
// 줄바꿈 + 출력 버퍼를 즉시 비움(flush, 즉시 출력), 출력이 많으면 느려짐
```