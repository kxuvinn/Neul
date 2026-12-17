# 🌙 Neul (늘) — 수면 주기 관리 데스크톱 앱

**1.5시간 수면 주기에 맞춰 잘 시간과 일어날 시간을 추천해 주는 수면 기록 프로그램**

<br>

## 📌 소개

불규칙한 수면은 잠을 오래 자도 개운하지 않은 원인이 됩니다.
Neul은 사람의 수면이 약 1.5시간 주기로 반복된다는 점을 이용해 깨기 좋은 기상 시간과 취침 시간을 계산해 주고, 매일의 수면을 기록해 평균 수면 시간과 수면 습관을 분석해 줍니다.

<br>

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| 회원가입 · 로그인 | 사용자별 데이터 분리, 비밀번호 해시 저장 |
| 기상 시간 추천 | 지금 자면 언제 일어나야 개운한지 수면 주기로 계산 |
| 취침 시간 추천 | 일어날 시간을 정하면 언제 자야 하는지 계산 |
| 수면 기록 | 취침 · 기상 시간을 입력해 날짜별로 저장 |
| 수면 분석 | 평균 수면 시간과 기록을 그래프로 확인 |

<br>

## 🛠 기술 스택

- Java · Swing · Gradle
- 데이터 저장: JSON 파일

<br>

## 📁 폴더 구조

```
src/main/java/
├── NEUL_MAIN.java                    # 시작점
├── ScreenController, PanelManager    # 화면 전환
├── *Panel.java                       # 화면 (로그인 · 메뉴 · 입력 · 추천 · 분석 ...)
├── SleepCalculator, SleepTime, WakeTime              # 수면 주기 계산
├── SleepRecord, SleepDataService, SleepDataManager   # 수면 기록 저장
└── User, UserService, AuthManager, PasswordUtil      # 회원 · 인증
```

<br>

## ▶️ 실행

```bash
./gradlew run      # Windows: gradlew.bat run
```
또는 IDE에서 `NEUL_MAIN.java`를 실행하세요.
