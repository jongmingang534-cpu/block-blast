# 🎮 블록 블라스트 (Block Blast)

8×8 보드에 블록을 쌓아 줄을 지우는 퍼즐 게임입니다. **웹(모바일·PC)** 과 **안드로이드 APK** 두 가지로 즐길 수 있고, 둘은 같은 `index.html` 하나로 동작합니다.

- 🌐 웹에서 바로 플레이: **https://jongmingang534-cpu.github.io/block-blast/**
- 📦 안드로이드 APK: [Releases](https://github.com/jongmingang534-cpu/block-blast/releases/latest) 에서 `block-blast.apk` 다운로드 (Actions 아티팩트 `block-blast-apk` 도 있음)

## 게임 규칙

| 항목 | 내용 |
| --- | --- |
| 보드 | 8×8 |
| 조각 | 한 번에 3개, 다 쓰면 새 3개 (1칸 / 2~5칸 직선 / 2×2·3×3 정사각형 / L·T·S·Z) |
| 기본 점수 | 놓은 블록의 **칸 수 × 1점** |
| 줄 클리어 | 1줄 10점 · 2줄 30점 · 3줄 60점 · 4줄 100점 · 5줄↑ 150점 |
| 콤보 | 클리어 후 **3수 이내**에 또 클리어하면 `COMBO x2`, `x3`… 로 배수 누적 (보너스 = 줄 보너스 × 콤보) |
| 올클리어 | 보드를 완전히 비우면 **+300점** 보너스 |
| 최고 점수 | `localStorage` 에 저장 |
| 게임 오버 | 남은 조각 중 어느 것도 놓을 수 없을 때 |
| 무료 이어하기 | **판당 1회**, 광고 없이 바로 이어서 플레이 (중앙 정리 + 새 조각 3개) |

## 조작

- 조각을 **터치/마우스로 끌어** 보드에 놓습니다. 손가락 아래에 가려지지 않도록 미리보기가 위로 떠 있고, 보드에는 반투명 고스트로 놓일 자리가 표시됩니다.
- `R` 다시 시작 · `M` 음소거 (PC)

## 구성

```
index.html                                    # 웹 게임 (Pages 배포 대상, 단일 파일)
android/                                      # 안드로이드 WebView 래퍼
  app/src/main/assets/index.html              # 위 파일과 동일한 사본 (오프라인 실행)
  app/src/main/java/com/kangjongmin/blockblast/MainActivity.java
.github/workflows/build-apk.yml               # main 푸시 시 debug APK 자동 빌드
```

## APK 빌드

`main` 브랜치에 푸시하면 GitHub Actions 가 JDK 17 + Gradle 8.7 로 `assembleDebug` 를 실행합니다.

```bash
# 로컬에서 직접 빌드하려면 (Android SDK + JDK 17 필요)
cd android && gradle assembleDebug
# 결과: android/app/build/outputs/apk/debug/app-debug.apk
```

워크플로가 만든 APK 받기:

```bash
gh run download -R jongmingang534-cpu/block-blast -n block-blast-apk
```
