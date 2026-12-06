# Week 3: Lotto

---

## 1. Feature Implementation List

---

### 1. Receive User Input
- Receive the purchase amount for lottery tickets.

### 2. Calculate and Display the Total Number of Purchased Tickets
- Calculate the total number of lottery tickets based on the purchase amount.
- Display the number of purchased tickets.

### 3. Generate Random Numbers for Purchased Tickets
- Generate 6 random numbers for each purchased lottery ticket.
- Sort the numbers in ascending order and store them.
- Display all purchased lottery numbers.

### 4. Receive Winning Numbers

### 5. Receive the Bonus Number

### 6. Calculate Winning Statistics

- Create an array of length 8, where each index represents the number of matching numbers.
  - Index `6` represents 2nd place.
  - Index `7` represents 1st place.
- Iterate through all purchased lottery tickets:
  - Count the number of matching numbers in each ticket.
  - Increment the value at `array[matchingCount]`.
  - If 5 numbers match, check whether the bonus number also matches.
  - If all 6 numbers match, increment the value at index `7`.

### 7. Calculate the Return Rate

- Use the array to calculate the total prize money.
  - Index `7` represents 1st place.
  - Index `3` represents 5th place.
- Calculate the return rate by dividing the total prize money by the purchase amount.
- Round the result to two decimal places.

---

## 2. Edge Cases & Input Validation

### 1. Lottery Purchase Amount
- The purchase amount must be in increments of 1,000 KRW.
- The input must be a positive integer (`/^[1-9]\d*$/`).
- The maximum value must not exceed the JavaScript `Number.MAX_SAFE_INTEGER` range.

### 3. Generate Random Numbers for Purchased Tickets
- Verify that each lottery ticket contains exactly 6 numbers.
- Verify that there are no duplicate numbers within a ticket.

### 4. Winning Number Input
- Verify that exactly 6 winning numbers are entered.
- Verify that all numbers are positive integers (`/^[1-9]\d*$/`).
- Verify that all winning numbers are within the valid range (integers from 1 to 45).
- Verify that there are no duplicate numbers.

### 5. Bonus Number Input
- Verify that the bonus number is a positive integer.
- Verify that the bonus number is within the valid range (1–45).
- Verify that the bonus number does not duplicate any of the winning numbers.

---

## 3. Challenges & Design Considerations

- **Improving Unit Test Coverage**
  - I expanded the unit tests compared to the previous assignment, where I felt my test coverage was insufficient.
  - I particularly focused on input validation, as I realized that my previous implementation did not thoroughly cover all validation cases.
  - I spent considerable time reviewing validation conditions and their execution order, and wrote more comprehensive unit tests to verify these cases.

- **Constant Management**
  - I aimed to replace hardcoded values with constants wherever possible.
  - To improve readability and make their purposes clear, I grouped related constants by category within `constant.js`.

- **Separation of Responsibilities**
  - I carefully considered which objects and classes should be responsible for each task.
  - I went through multiple refactoring iterations to establish clear responsibilities while avoiding unnecessary class proliferation.

During this assignment, I found that there were more edge cases and implementation details than I had initially expected, making it more challenging to keep the code clean and well-structured.

As the number of functions and code components increased, separating responsibilities also became increasingly difficult.

Although there is still room for improvement, I would appreciate any feedback on my implementation and design decisions.

</br></br>

# [3주차] 로또

----

## 1. 구현할 기능 목록

----

### 1. 입력값 받기 : 로또 구입 금액 입력받기
### 2. 구매한 로또의 총 갯수를 구하고, 문구를 출력한다.
### 3. 구매한 로또들의 랜덤 번호 생성
- 구매한 로또번호들의 6가지 랜덤 번호를 생성한다
- 오름차순으로 정렬하여 저장한다
- 구매한 로또 번호를 출력한다.
### 4. 당첨 번호를 입력받는다
### 5. 보너스 번호를 입력받는다.
### 6. 당첨 통계를 구한다
-  각각의 index가 일치한 숫자의 갯수를 의미하는 길이가 8인 배열을 만든다. (index = 6은 2등을, index = 7은 1등을 의미한다.)
- 구매한 로또들을 순회
  -  하나의 로또에서 몇개의 번호가 맞았는지 구한다.
  - 배열[일치한 갯수] 에 값을 증가시킨다.
  - 만약 5개 맞았다면, 보너스 번호 일치 여부를 확인한다
  - 만약 6개 맞았다면, index = 7에 저장한다.
### 7. 수익률을 계산한다

- 배열을 사용하여 (index = 7 은 1등 ... index = 3 은 5등) 당첨금의 합을 구한다
- 당첨금/지불한 값으로 수익률을 계산한다
- 소수점 둘째 자리에서 반올림한다

----

## 2. 예외 케이스
### 1. 로또 구입 금액 입력받기
- 1000원 단위 금액이 아닌 경우
- 양의 정수를 입력했는가(/^[1-9]\d*$/)
- 최대값 제한 (SAFE INTEGER 범위)

### 3. 구매한 로또들의 랜덤번호 생성
- 로또 번호의 수가 6개인지 확인
- 로또 번호에 중복이 없는지 확인

### 4. 로또 당첨 번호 입력
- 당첨번호가 6개가 아닌 경우 
- 양의 정수를 입력했는가 (/^[1-9]\d*$/)
- 당첨번호가 유효범위 내에 있지 않은 경우 (1~45의 정수가 아님)
- 중복된 수를 입력한 경우

### 5. 보너스 번호 입력
- 양의 정수를 입력했는가
- 당첨번호가 유효범위 내에 있지 않은 경우
- 당첨 번호와 중복되는지 여부

---

## 3. 고민한 부분
- 지난 회차에서 미흡하다고 생각했던 Unit Test를 상세히 추가했습니다.
  특히, validation Check를 꼼꼼하게 하지 못했다고 생각해서, 검사하는 부분 및 순서에 시간을 많이 사용하였습니다. 또한, 해당 부분을 중점으로 unit test를 좀 더 꼼꼼하게 작성하였습니다.
- 상수화에 대한 고민. 상수화를 최대한 하되, 구분이 되도록 constant.js 파일 내에서도 관련 그룹으로 묶어 용도를 명확히 하고자 노력했습니다.
- 책임의 분리. 어떤 객체, 클래스에 책임을 두어야 할지 고민하면서, 객체가 너무 많아지지 않도록 여러번의 refactoring을 거쳤습니다. 

이번 과제는 구현하면서 세세한 부분이 생각보다 많아, 제가 생각한 것보다 코드를 깔끔하게 작성하기 어려웠습니다. <br/>
또한, 코드와 함수가 많아지니 책임의 분리가 어려웠습니다. 부족한 코드지만 많은 피드백 부탁드립니다.
