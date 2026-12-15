# 👑 20대 라스트 무도회

일신여고 1학년 2반, 여섯 공주의 20대 마지막 무도회 초대장입니다.

**2026년 12월 19일 토요일 오후 5시 · 라멜 스튜디오**

내덕동 용준빌딩 (충북 청주시 청원구 무심동로 648-1) · 드레스코드 올 블랙, 포인트로 레드 가능

---

## 💌 공주별 초대장 주소

각자에게 자기 링크를 보내주세요. 캐릭터와 받는 사람 이름이 다르고, 나머지 내용은 모두 같습니다.

| 공주 | 칭호 | 초대장 주소 |
|------|------|-------------|
| 민희 | Red Apple | https://mini513.github.io/princess-party-invitation/minhee/ |
| 수진 | Frog Crown | https://mini513.github.io/princess-party-invitation/sujin/ |
| 정희 | Glass Slipper | https://mini513.github.io/princess-party-invitation/junghee/ |
| 주은 | Star Balloon | https://mini513.github.io/princess-party-invitation/jueun/ |
| 민영 | Rose Garden | https://mini513.github.io/princess-party-invitation/minyoung/ |
| 유진 | Silver Sword | https://mini513.github.io/princess-party-invitation/yujin/ |

기본 초대장: https://mini513.github.io/princess-party-invitation/

---

## 🏰 초대장 구성

열면 밤하늘에 궁전 문이 닫혀 있습니다. **문을 두 번 두드리면** 문이 열리고, 호박이 "쇼로롱~" 하고 마차로 변합니다. 마차 창문에는 그 초대장의 주인공 공주가 타고 있습니다. 마차가 지나가면 초대장이 나타납니다.

급할 때는 아래 **그냥 바로 보기** 버튼으로 건너뛸 수 있습니다.

### 담긴 내용

- 일시 · 장소 · 드레스코드 · 챙길 것
- **선물 교환식** — 망한 선물(5,000원 이하, 벌칙 있음) + 야르 선물, 제비뽑기로 두 번 교환
- **목표 케이크** — 빨간 깃발에 20대에 이룬 것 3개, 노란 깃발에 30대에 이루고 싶은 것 3개
- 파티 날까지 남은 날짜 자동 표시

### 👑 공주 대기실

초대장 아래 액자 6개에 내 액자를 눌러 참석을 수락합니다. 채워진 내 액자를 다시 누르면 취소할 수 있습니다.
**여섯 자리가 모두 차면** 공주들이 둥근 테이블에 둘러앉아 엽떡을 나눠 먹는 파티 장면이 열립니다. 냄비를 누르면 한 명씩 한 입 먹고, 사진으로 저장할 수 있습니다.

- 주소 끝에 `?party` → 6명이 안 모여도 파티 장면 미리 보기
- 주소 끝에 `?reset` → 이 기기에 저장된 수락 기록 초기화
- 공유 대기실: 각 페이지의 `var DB_URL = '...'`에 Firebase Realtime Database 주소를 넣으면 수락 기록이 모두에게 실시간으로 공유됩니다. 보안 규칙은 `firebase-rules.json`을 Firebase 콘솔 → Realtime Database → 규칙 탭에 붙여 넣습니다. 비어 있으면 각자의 기기(브라우저)에만 저장됩니다

---

## 🌿 브랜치 구조

```
초대장1               기본 초대장 + 공개 주소 (GitHub Pages가 띄우는 브랜치)
├── index.html
├── minhee/index.html
├── sujin/index.html
└── ... (공주 6명)

초대장1_민희          민희 공주 전용 브랜치
초대장1_수진          수진 공주 전용 브랜치
초대장1_정희
초대장1_주은
초대장1_민영
초대장1_유진

6공주                 공주 캐릭터 원본 (6인 카드)
```

`초대장1`이 원본입니다. 내용을 고치면 여섯 브랜치와 공개 주소가 함께 갱신되고, 공주 캐릭터·칭호·받는 사람 이름만 각자의 것으로 바뀝니다.

캐릭터 그림은 `6공주` 브랜치에서 가져옵니다.
