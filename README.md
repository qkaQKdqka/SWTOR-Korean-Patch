<h1 align="center">스타워즈 : 구공화국 온라인 한국어 Ai 패치</h1>

<p align="center">
  <strong>STAR WARS™: The Old Republic™</strong><br />
  AI 번역과 검수를 거쳐 만든 비공식 한국어 패치입니다.
</p>

<p align="center">
  <strong><a href="https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/download/v0.7c-beta/SWTOR_Korean_Patch_v0.7c_Beta.zip">한국어 패치 다운로드 · v0.7c Beta</a></strong> (ZIP, 46.60 MiB)
</p>

<p align="center">
  <a href="#설치-방법">설치 방법</a> ·
  <a href="#폰트-변경">폰트 변경</a> ·
  <a href="#복원-및-제거">복원 및 제거</a> ·
  <a href="#번역-안내-및-오류-제보">오류 제보</a> ·
  <a href="#패치버전-및-업데이트">업데이트</a>
</p>

## 설치 방법

게임을 8.0c로 업데이트한 뒤 게임과 런처를 종료해 주세요. 한글이 네모로 보이거나 영어로 돌아갔어도 이전 패치를 먼저 복원할 필요는 없습니다.

1. 원하는 위치에 ZIP 파일의 압축을 모두 풀어 주세요. **이전 패치 폴더에 덮어쓰지 마세요.**
2. 압축을 푼 폴더에서 아래 두 파일 중 **하나만** 실행하세요.

   | 원하는 설치 방식 | 실행할 파일 |
   | --- | --- |
   | 기본 설치 | `INSTALL.bat` |
   | 직접 설치한 한글 폰트와 UI를 유지하고 번역만 설치 | `INSTALL_KEEP_FONT.bat` |

3. 경로를 직접 입력하라는 메시지가 나오면 **게임 설치 폴더**를 지정하세요. `Assets`와 `swtor` 두 폴더가 나란히 보이는 곳입니다.
4. **적용 완료** 또는 **번역 설치 완료**가 표시되면 게임을 실행하세요.

> [!IMPORTANT]
> **설치 전 상태는 자동으로 백업됩니다.** 복원을 위해 다음 두 폴더를 보관해 주세요.
> - 현재 버전의 ZIP 파일을 풀어 둔 패치 폴더
> - 게임 설치 폴더에 자동으로 생성된 백업 폴더 (v0.7c Beta의 경우 `_SWTOR_KO_07C_BETA_27615155_PREVIOUS`)

설치나 복원에 문제가 생기면 `사용법.txt`를 확인해 주세요. `CHECK.bat`을 실행하면 게임 파일을 변경하지 않고 패치 폴더에 진단 결과를 TXT 파일로 저장합니다.

## 폰트 변경

1. `폰트_미리보기.png`에서 6가지 폰트의 예시를 볼 수 있습니다.
2. 게임과 런처를 모두 종료하고 `CHANGE_FONT.bat`을 실행하세요.
3. 원하는 폰트 번호를 입력하세요. **1**은 기본 폰트, **0**은 취소입니다.

`INSTALL_KEEP_FONT.bat`으로 번역만 설치한 경우에는 폰트 변경 메뉴를 사용할 수 없습니다.

## 복원 및 제거

### 패치 설치 직전 상태로 되돌리기

게임과 런처를 모두 종료한 뒤 **현재 패치 폴더**에서 `RESTORE.bat`을 실행하세요. 이전 버전의 ZIP 파일이나 패치 폴더는 필요하지 않습니다.

- 8.0c 업데이트 후 v0.7c Beta를 설치했다면 설치 직전의 8.0c 상태로 돌아갑니다. 설치 전부터 한글이 네모로 보였다면 복원 후에도 같은 증상이 나타날 수 있습니다.
- 영어 원본에 한국어 패치를 처음 설치했다면 영어 원본으로 돌아갑니다.

### Steam에서 한국어 패치 제거하기

패치를 여러 번 업데이트했더라도 `RESTORE.bat`을 먼저 실행할 필요는 없습니다.

1. 게임과 런처를 모두 종료하세요.
2. Steam 라이브러리에서 **STAR WARS™: The Old Republic™**을 우클릭하고 **속성**을 선택하세요.
3. **설치된 파일**에서 [게임 파일 무결성 검사](https://help.steampowered.com/ko/faqs/view/0C48-FCBD-DA71-93EB)를 실행하세요.
4. 검사와 다운로드가 모두 끝나면 게임을 실행하세요.

Steam에서 현재 제공하는 영어 원본으로 돌아갑니다. 게임 설치 폴더에 백업 폴더가 남아 있을 수 있습니다.

<details>
<summary><strong>패치 파일 구성 보기</strong></summary>

| 파일 또는 폴더 | 용도 |
| --- | --- |
| `INSTALL.bat` | 한국어 패치 기본 설치 |
| `INSTALL_KEEP_FONT.bat` | 직접 설치한 한글 폰트와 UI를 유지하고 번역만 설치 |
| `CHANGE_FONT.bat` | 폰트 변경 |
| `RESTORE.bat` | 이번 패치를 설치하기 직전 상태로 복원 |
| `CHECK.bat` | 설치 상태와 백업 파일 확인 |
| `폰트_미리보기.png` | 폰트 6종 비교 |
| `사용법.txt` | 자세한 사용법과 문제 해결 안내 |
| `FONT_LICENSE.txt` | 폰트 출처 및 라이선스 |
| `DATA/` | 패치 데이터 |

</details>

## 번역 안내 및 오류 제보

| 번역자 | 문의 및 오류 제보 |
| :---: | :---: |
| 밤빵밤 | RPG 갤러리 · [GitHub 오류 제보](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/issues/new/choose) |

본 패치는 **STAR WARS™: The Old Republic™의 비공식 한국어 AI 번역 패치**로, 상업적 목적 없이 제작·배포하는 팬 프로젝트입니다.

v0.7c Beta 기준으로 게임 내 문자열 **753,580개**에 한국어 번역을 적용했습니다. AI 번역과 검수를 병행했지만, 분량이 방대해 다음과 같은 문제가 남아 있을 수 있습니다.

- 오역이나 의역으로 원문의 의미나 뉘앙스가 달라진 부분
- 표현이 어색하거나 해당 장면의 문맥에 맞지 않는 번역
- 같은 대상을 가리키는 용어나 표현이 통일되지 않은 부분
- 번역되지 않고 영어로 남아 있는 문구

문제를 발견하시면 **RPG 갤러리**에 글을 남기거나 아래 GitHub 양식으로 제보해 주세요.

**[번역 오류 제보](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/issues/new?template=translation.yml)**　·　**[설치·실행 오류 제보](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/issues/new?template=install.yml)**　·　[기존 제보 보기](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/issues)

GitHub에 제보하려면 로그인이 필요하며, 작성한 내용과 첨부 파일은 공개됩니다.

사정상 바로 수정하기는 어렵지만, 제보해 주신 내용은 검토 후 주기적인 업데이트에 반영할 예정입니다. 단, 게임의 업데이트로 패치가 깨지거나 오류가 생겼을 경우엔 최대한 빠르게 대응해보겠습니다.

### 왜 존댓말과 반말이 섞이나요?

SWTOR에서는 여러 NPC의 대사나 플레이어의 대화 선택지가 **하나의 문자열 ID를 공유하는 경우**가 많습니다. 같은 ID에는 한국어 번역을 하나만 넣을 수 있어, 한 장면의 말투를 수정하면 같은 ID를 쓰는 다른 장면의 대사도 함께 바뀝니다.

예를 들어 영어에서는 상관과 부하가 서로에게 똑같이 “Are you ready?”라고 물을 수 있습니다. 한국어로는 상관이 “준비됐나?”, 부하가 “준비되셨습니까?”라고 묻는 편이 자연스럽지만, 두 대사가 같은 ID를 쓰면 이렇게 말투를 나눌 수 없습니다.

이런 경우에는 가능한 범위에서 프랑스어·독일어처럼 상대에 따라 말투를 구분하는 언어의 현지화 사례를 참고했습니다. 여러 장면에 두루 어울리는 **중립적인 표현**을 우선 사용했지만, 일부 장면에서는 여전히 인물 간의 관계나 상황에 맞지 않는 존댓말이나 반말이 나올 수 있습니다.

## 패치버전 및 업데이트

**12.23 · v0.7c Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.7c-beta)

- 8.0c 업데이트 대응 패치

**12.22 · v0.7b Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.7b-beta)

- 8.0b 업데이트 대응 패치

**12.18 · v0.7a Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.7a-beta)

- 8.0a 업데이트 대응패치

**12.17 · v0.7 Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.7-beta)

- 8.0 확장팩 업데이트로 추가된 대사와 게임 내 문구를 번역했습니다.

**12.16 · v0.6 Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.6-beta)

- 8.0 확장팩 대응패치 및 추가된 UI 번역

**12.16 · v0.5 Beta**

- 스킬 명칭 소폭 수정

**12.15 · v0.4 Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.4-beta)

- 아이템 명칭 소폭 수정

**12.15 · v0.3 Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.3-beta)

- 누락되었던 아이템, 퀘스트, 기술, 업적, 코덱스 등 게임 내 문구 **51,053개**의 번역을 다듬었습니다.

**12.14 · v0.2 Beta**　·　[릴리스 안내](https://github.com/qkaQKdqka/SWTOR-Korean-Patch/releases/tag/v0.2-beta)

- Steam에서 게임을 처음 설치한 후 한글이 □로 표시되던 폰트 오류를 수정했습니다.

## 이용 시 주의사항

- 게임 업데이트나 운영 정책 변경에 따라 패치가 작동하지 않을 수 있습니다. **결제 전에는 가급적 무료로 플레이하며 패치가 정상적으로 작동하는지 확인해 주세요.**
- 패치 사용으로 발생하는 게임 오류, 데이터 손실, 계정 문제 등에 대해서는 배포자가 책임지기 어렵습니다.
- 게임 구독, 유료 콘텐츠, Cartel Coins 등의 구매는 이용자 본인의 판단과 책임하에 진행해 주세요. 패치 사용이나 호환성 문제로 발생한 금전적·시간적 손실은 보상하지 않습니다.
- 이 패치는 비영리 팬 프로젝트입니다. 무료로 배포하며, 판매나 상업적 재배포는 허용하지 않습니다.
- STAR WARS, STAR WARS: The Old Republic 및 게임 내 명칭·이미지·그래픽·음원 등의 권리는 각 권리자에게 있습니다.

## Special Thanks

SWTOR 한국어 번역에 도움을 주신 **Krestnik02**, **JediKnightChannel**, 그리고 러시아 SWTOR 현지화 커뮤니티에 감사드립니다.
