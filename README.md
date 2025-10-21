# 🎮 Unity Connect Four with AI
> C++ AI 알고리즘을 C#과 Unity 3D 게임으로 완벽하게 포팅하여 **신속한 기술 학습 능력**과 **시스템 통합 역량**을 증명하는 포트폴리오 프로젝트

[![Unity](https://img.shields.io/badge/Unity-2022.3%20LTS-black?logo=unity)](https://unity.com/)
[![C#](https://img.shields.io/badge/C%23-11.0-blue?logo=csharp)](https://docs.microsoft.com/en-us/dotnet/csharp/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)


![Unity Connect Four Game Preview](src/imgs/preview.png)

---

<br>


## 🎯 프로젝트 개요

* **S (Situation - 상황)**: [Game AI Search Algorithms](https://github.com/ahfmrptEkd/game_ai_search_algorithms)라는 C++ 콘솔 기반의 AI 알고리즘 프로젝트를 보유했습니다. 이 프로젝트는 알고리즘의 우수성에도 불구하고, 시각적 요소나 사용자 상호작용, 시스템 통합(UI, 물리, 오디오) 역량을 보여주기에는 한계가 명확했습니다.

* **T (Task - 과제)**: C++ 기술 스택에서 C#과 Unity라는 완전히 새로운 상용 게임 엔진으로 신속하게 전환하는 능력을 증명하는 것이 목표였습니다. 구체적으로, C++ AI 로직을 C#으로 포팅하고, 이를 중심으로 3D 그래픽, UI, 물리 엔진을 갖춘 완전한 게임을 개발해야 했습니다.

* **A (Action - 실행)**:
  1. **AI 로직 포팅**: 3가지 핵심 AI 알고리즘(Random, Alpha-Beta, MCTS)을 C#으로 성공적으로 포팅했습니다.
  2. **클린 아키텍처 설계**: AI 및 게임 로직(`Core`)을 Unity 엔진의 `MonoBehaviour`(`Unity`)와 명확히 분리하여, 테스트와 유지보수가 용이한 구조를 설계했습니다.
  3. **3D 시각화 및 물리**: `BoardManager`를 구현하여 게임 상태를 3D 프리팹으로 시각화하고, `Rigidbody`와 `Coroutine`을 사용해 부드럽고 현실적인 디스크 낙하 애니메이션을 구현했습니다.
  4. **UI/UX 완성**: `GameManager`를 중심으로 난이도 선택 드롭다운, 턴 표시기, 게임 오버 패널, 일시정지 메뉴 등 완전한 게임 플레이 루프를 구축했습니다.

* **R (Result - 결과)**:
  1. **기술 증명**: C++에서 C#/Unity 생태계로의 **신속한 기술 적응력**과 **빠른 학습 곡선**을 성공적으로 입증했습니다.
  2. **완성도**: 단순한 기술 데모가 아닌, 3단계 AI 난이도, 오디오, UI/UX를 갖춘 **배포 가능한 수준의 3D 게임**을 완성했습니다.
  3. **아키텍처**: 확장 가능하고 유지보수성이 높은 소프트웨어 아키텍처(로직과 뷰의 분리)를 새로운 프레임워크에서 성공적으로 적용했습니다.

---
<br>

## 🎯 목표 및 과제

이 프로젝트의 핵심 목표는 C++ 기술 스택을 C#과 Unity라는 완전히 새로운 환경으로 이전하는 과정 그 자체였습니다.

* **핵심 목표**: C++ 알고리즘을 C#으로 포팅하며 **신속한 언어 학습 및 프레임워크 적응 능력**을 증명
* **세부 과제**:
  1. **AI 알고리즘 포팅**: 3가지 AI 알고리즘(Random, Alpha-Beta, MCTS)을 C#으로 완벽히 재구현
  2. **3D 시각화**: Unity 엔진을 활용하여 게임 보드와 디스크를 3D로 시각화하고, Rigidbody를 사용한 물리 기반 디스크 낙하 구현
  3. **UI/UX 구축**: 난이도 선택 드롭다운, 턴 표시기, 게임 오버 패널, 일시정지 기능 등 완전한 게임 경험 제공
  4. **클린 아키텍처 설계**: AI 및 게임 로직(Core)을 Unity의 MonoBehaviour(Unity)와 분리하여 테스트와 유지보수가 용이한 구조 설계

---
<br>

## 🛠️ 기술적 구현 (Action)

### 1. 아키텍처: 로직과 뷰의 분리

프로젝트의 가장 큰 특징은 **핵심 로직과 Unity 엔진의 명확한 분리**입니다.

* **`Core` (순수 C#)**:
  * `GameState`, `ConnectFourState` 등 Unity에 전혀 의존하지 않는 순수 C# 클래스로 게임의 상태와 규칙을 정의했습니다.
  * C++에서 포팅된 AI 알고리즘 역시 이 순수 C# 로직 위에서만 동작합니다.

* **`Algorithms` (AI 로직)**:
  * `IAlgorithm` 인터페이스를 정의하고, `AlgorithmFactory`를 통해 'Easy'(Random), 'Normal'(Alpha-Beta), 'Hard'(MCTS) 알고리즘을 생성하는 **전략(Strategy) 패턴**과 **팩토리(Factory) 패턴**을 적용했습니다.

* **`Unity` (Unity 종속)**:
  * `GameManager`: 게임의 전체 흐름을 관리하며, `Core`의 `ConnectFourState`를 참조하여 게임 상태를 UI에 반영합니다.
  * `BoardManager`: `Core`의 보드 상태(`int[,]`)를 받아 3D 프리팹을 생성하고, 클릭 이벤트를 처리하며, Coroutine을 사용한 부드러운 디스크 낙하 애니메이션을 구현했습니다.
  * `AudioManager`: **싱글톤(Singleton) 패턴**을 사용하여 게임 내 모든 사운드 이펙트를 관리합니다.
<br>

### 2. 핵심 기능: AI 알고리즘 포팅

* **Easy (RandomAlgorithm)**: 유효한 수 중 이기거나 지는 수를 간단히 확인하고, 그 외에는 중앙에 가중치를 둔 랜덤 선택을 합니다.
* **Normal (NormalAlgorithm)**: 재귀적 Minimax 탐색과 Alpha-Beta 가지치기를 C#으로 구현하여 전략적인 수를 계산합니다.
* **Hard (HardAlgorithm)**: 가장 복잡한 알고리즘으로, UCB1을 사용한 노드 선택, 랜덤 플레이아웃(시뮬레이션), 역전파 등 MCTS의 4단계를 C#으로 완벽하게 포팅하여 가장 강력한 AI를 구현했습니다.
<br>

### 3. Unity 3D 통합

* **물리 기반 낙하**: 플레이어나 AI가 수를 둘 때, `BoardManager`는 디스크 프리팹을 생성하고 Rigidbody를 잠시 활성화하여 중력의 영향을 받게 합니다.
* **부드러운 애니메이션**: 디스크가 목표 위치에 도달하면 Rigidbody를 비활성화하고, `Vector3.Lerp`와 Ease-out 곡선을 사용한 Coroutine을 실행하여 부드럽게 자리에 안착하는 시각적 완성도를 더했습니다.

---
<br>

## 📊 결과 및 성과 (Result)

### 1. 주요 성과: 빠른 학습 및 적용

* **C++ → C# 포팅 완료**: 3가지 핵심 AI 알고리즘(MCTS, Alpha-Beta, Random)을 C#으로 성공적으로 포팅
* **Unity 프레임워크 습득**: 3D 객체 제어, 물리(Rigidbody), UI(TextMeshPro), 오디오 등 Unity 핵심 기능을 학습하고 통합
* **완전한 게임 개발**: 1,000+ 라인의 C# 코드로 UI/UX, 오디오, 3D 시각화가 포함된 완전한 3D 게임을 구현

### 2. 게임 기능

* **3단계 AI 난이도**: Easy(Random), Normal(Alpha-Beta), Hard(MCTS) 제공
* **3D 시각화**: 물리 기반의 현실적인 디스크 낙하 애니메이션
* **완전한 UI/UX**: 턴 표시기, 게임 오버 화면, 일시정지(ESC) 및 재시작/종료 기능
* **오디오 통합**: 디스크 낙하 사운드 이펙트 적용

---
<br>

## 📁 프로젝트 구조

프로젝트는 핵심 로직(`Core`, `Algorithms`)과 Unity 종속 코드(`Unity`)로 명확히 분리되어 있습니다.

```
UnityAlgorithms/
└── Assets/Scripts/
    ├── Core/                 # (순수 C#) Unity에 독립적인 핵심 게임 로직
    │   ├── GameState.cs      # 게임 상태 추상 클래스
    │   ├── ConnectFourState.cs # Connect Four 게임 규칙 및 상태
    │   ├── GameConstants.cs  # 게임 상수 (보드 크기 등)
    │   └── Coord.cs          # 좌표 구조체
    │
    ├── Algorithms/           # (순수 C#) AI 알고리즘 구현
    │   ├── Core/             # 알고리즘 인터페이스 및 팩토리
    │   │   ├── IAlgorithm.cs     # AI 알고리즘 전략 패턴 인터페이스
    │   │   ├── AlgorithmFactory.cs # AI 객체 생성 팩토리
    │   │   └── AlgorithmParams.cs  # AI 파라미터
    │   ├── RandomAlgorithm.cs    # Easy 난이도
    │   ├── NormalAlgorithm.cs    # Normal 난이도 (Alpha-Beta)
    │   └── HardAlgorithm.cs      # Hard 난이도 (MCTS)
    │
    └── Unity/                # (Unity 종속) 3D 시각화 및 상호작용
        ├── GameManager.cs    # 게임 흐름, 턴 관리, UI 제어
        ├── BoardManager.cs   # 3D 보드 생성, 디스크 배치, 물리/애니메이션
        ├── AudioManager.cs   # 사운드 재생 (싱글톤)
        └── DropdownConnector.cs # UI 드롭다운 연결 헬퍼
```

---
<br>

## 🚀 시작하기 (Getting Started)

### 필수 조건

- Unity 2022.3 LTS 이상

### 설치 및 실행

1. **저장소 클론**

   ```bash
   git clone https://github.com/ahfmrptEkd/connect4wai.git
   cd connect4wai
   ```

2. **Unity에서 열기**
   * Unity Hub 실행
   * "Open" 클릭 → `UnityAlgorithms` 폴더 선택
   * Unity가 모든 에셋을 자동으로 가져옵니다.

3. **플레이**
   * `Assets/Scenes/MainScene` (또는 메인 씬)을 엽니다.
   * Unity 에디터에서 Play 버튼을 누릅니다.

---
<br>

## 🎮 게임 방법

1. **난이도 선택**: 게임이 시작되면 우측 하단의 드롭다운에서 `Easy`, `Normal`, `Hard` 중 AI 난이도를 선택합니다.
2. **수 두기**: 플레이하고 싶은 보드의 컬럼을 마우스로 클릭하여 빨간색 디스크를 떨어뜨립니다.
3. **AI 응답**: 1.5초 후 AI가 노란색 디스크를 둡니다.
4. **승리 조건**: 가로, 세로, 또는 대각선으로 자신의 디스크 4개를 먼저 연결하면 승리합니다.
5. **게임 조작**:
   * **ESC**: 게임 일시정지/재개
   * **Play Again**: (게임 오버 시) 새 게임 시작
   * **Quit**: 애플리케이션 종료

---
<br>

## 🔗 관련 링크

* **원본 C++ 프로젝트**: [Game AI Search Algorithms](https://github.com/ahfmrptEkd/game_ai_search_algorithms)
* **본 프로젝트 저장소**: [https://github.com/ahfmrptEkd/connect4wai](https://github.com/ahfmrptEkd/connect4wai)

---

## 📄 라이선스

이 프로젝트는 MIT 라이선스에 따라 라이선스가 부여됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.
