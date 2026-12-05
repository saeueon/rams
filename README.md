# Rams Touch Archive

디터 람스(Dieter Rams)의 대표작 8점을 웹에서 직접 만지고, 소리를 들어보는 3D 웹앱입니다.
링으로 떠 있는 제품을 넘겨 보고, 하나를 열면 덮개, 버튼, 다이얼, 레버를 드래그하거나 클릭해서 작동시킬 수 있습니다.

## 수록 작품

| # | 제품 | 연도 | 해볼 수 있는 것 |
|---|---|---|---|
| 01 | SK 4 라디오 포노 | 1956 | 아크릴 덮개 열기, LP에 톤암 올리기, Phono/라디오 버튼, 노브 |
| 02 | T 3 포켓 라디오 | 1958 | 선국 다이얼, 음량 휠, 뒷면 MW 스위치 |
| 03 | TP 1 라디오 포노 | 1959 | 7인치 싱글을 허브에 끼우고 바늘 레버로 재생, 라디오 |
| 04 | AB 20 tb 알람시계 | 1975 | 현재 시각, 알람 맞추기와 울리기, 세계시각 덮개 |
| 05 | TG 60 릴 테이프 | 1965 | 덮개, 전원 로커, 재생 키, 롤러 레버, 속도, 트랙 노브 |
| 06 | T 2 실린더 라이터 | 1968 | 버튼을 눌러 점화 |
| 07 | SK 2 소형 라디오 | 1955 | 선국 링으로 방송 찾기, 음량과 MW, UKW 밴드 노브, 뒷면 Ton 노브 |
| 08 | ET 66 계산기 | 1987 | 실제 계산, 케이스에서 꺼내기 |

## 실행

빌드 없이 `index.html` 하나로 동작합니다. 로컬 서버로 열어 주세요.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 음악 파일

레코드, 테이프, 라디오 방송은 `audio/` 폴더의 mp3 파일 중 하나를 랜덤으로 재생합니다.
비상업 개인 작업으로, 사용이 확인된 음원 5곡이 포함되어 있습니다.
(`index.html`의 `MUS.urls` 목록에서 파일 이름을 바꿀 수 있습니다.)

```
audio/goldenhour.mp3
audio/her.mp3
audio/thisiswhatautumnfeelslike.mp3
audio/thisiswhatfallinginlovefeelslike.mp3
audio/thisiswhatwinterfeelslike.mp3
```

## 사용 기술

- Three.js r128 (CDN) — 모델은 전부 코드로 생성
- Web Audio API — 기계음, 잡음, 모터음은 합성, 음악만 파일 재생
- 스튜디오 HDRI: Poly Haven `studio` (CC0, `@pmndrs/assets` 경유)

개인 학습용 작업입니다. 제품 디자인의 권리는 각 권리자에게 있습니다.
