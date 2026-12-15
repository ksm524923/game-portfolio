# Game Portfolio

Java와 C#으로 만든 2D 미니 게임 4종입니다.

| 게임 | 언어 / UI | 주요 기능 |
| --- | --- | --- |
| VERDANT OATH | Java / Swing | 탐험, 근접 전투, 물약, 보스 |
| NEON TETRIS | Java / Swing | 회전, 하드 드롭, 다음 블록, 줄 제거 |
| STARFALL | C# / Windows Forms | A/D 이동, 우클릭 연사, 낙하 운석 |
| CHARGE LEAP | C# / Windows Forms | 충전 후 전진 점프, 체크포인트 |

## 실행
Java 21 이상에서 각 Java 폴더를 열고 아래와 같이 실행합니다.

```sh
javac -encoding UTF-8 ForestRPG.java
java ForestRPG
```

테트리스는 파일명과 클래스명을 `NeonTetris`로 바꿉니다.

C# 게임은 Windows와 .NET 10 Desktop SDK가 필요합니다. 각 C# 폴더에서 실행합니다.

```sh
dotnet run
```

게임 시작: Enter. 일시정지: P. 다시 시작: R.
자세한 조작과 게임 규칙은 [플레이 설명서](PLAY_GUIDE.md)를 참고하세요.

## 실행 화면
![Java RPG](screenshots/01_RPG.png)
![Java Tetris](screenshots/02_Tetris.png)
![C# Charge Leap](screenshots/04_ChargeLeap.png)

## 확인 상태
네 게임 모두 컴파일에 성공했습니다. RPG, 테트리스, Charge Leap은 실제 실행 화면을 확인했으며 테트리스 하드 드롭의 점수 증가도 확인했습니다. Starfall은 이 PC의 Windows 애플리케이션 제어 정책(0x800711C7)에 의해 실행이 차단되어 플레이 검증을 완료하지 못했습니다.

외부 이미지·음악 에셋 없이 도형으로 화면을 구성했습니다. 생성형 AI의 도움을 받아 제작했습니다.
