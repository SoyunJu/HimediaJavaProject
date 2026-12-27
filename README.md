# Himedia Java Project

Java 문법을 배우며 작성한 예제 모음입니다(2022년 12월).

`Java`

<img src="docs/images/lotto.png" width="620" alt="로또 예제 실행 화면">

> `test.system.LottoResult` 실행 화면

## 내용

| 패키지 | 주제 |
|---|---|
| [`palymarphism`](src/palymarphism) | 상속, 다형성, 다운캐스팅 |
| [`mypackage`](src/mypackage) · [`otherpackage`](src/otherpackage) | 접근 제한자와 패키지 |
| [`staticfield`](src/staticfield) | static 필드와 초기화 블록 |
| [`test`](src/test) | 추상 클래스, 제네릭, 사용자 정의 예외, 메서드 오버로딩 |
| [`test/system`](src/test/system) | 컬렉션, 날짜·시간, 래퍼 클래스 비교, 콘솔 입력, 로또 |
| [`mybank`](src/mybank) | 계좌 클래스 연습 |

## 실행

```bash
javac -encoding UTF-8 -sourcepath src -d out src/test/system/LottoResult.java
java -cp out test.system.LottoResult
```

번호는 `3,11,24,36,41,7`처럼 쉼표로 구분해 입력합니다.
