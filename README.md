<img src="./studio.png" width="100%" alt="서울의 밤을 배경으로 다람쥐와 로봇 팔, 달력이 놓인 픽셀 작업실">

<div align="center">

# 장창엽 · Changyub Jang

**AI 영상 기획 · 사운드 디자인 · 인터랙티브 콘텐츠**

피아노를 연주하고 영상을 편집하다가, 관객이 직접 다음 장면을 여는 작업을 시작했습니다.<br>
어떤 소리를 먼저 들려줄지, 관객의 손이 어디에서 멈출지 생각하며 만듭니다.

</div>

## 소리로 여는 장면

### [심층화 〈CorDive〉](https://github.com/Nickey302/Cordive)　·　ATC 2024

**눈을 감아도 물속으로 들어가는 순간을 알 수 있을까?**

팀에서 관객의 손동작과 장면에 맞춰 소리를 연결했습니다. 화면을 누르면 효과음이 시작되고 배경음은 0.5초 동안 −40 dB까지 내려갑니다. 잠수하기 전에 손을 떼면 음악이 돌아옵니다.

`Next.js`　`React Three Fiber`　`Tone.js`

[누르기와 놓기](https://github.com/Nickey302/Cordive/blob/809242677f8e63578299cf4d9f8c0f85107c3384/src/components/main/Experience.jsx#L146-L173)　·　[장면 전환 시 소리 정리](https://github.com/Nickey302/Cordive/blob/809242677f8e63578299cf4d9f8c0f85107c3384/src/app/SoundManager.js#L62-L85)　·　[내 작업 커밋](https://github.com/Nickey302/Cordive/commit/91d74ff2d9dfa459f07a824a753f553ae4f99a92)

<details>
<summary>코드 보기　·　손끝으로 조절하는 음량</summary>

```js
// handleHoldStart
bgmSound.player.volume.rampTo(-40, 0.5);

// handleHoldEnd
bgmSound.player.volume.rampTo(SCENE_SOUNDS.MAIN.BGM.options.volume, 0.5);
```

두 이벤트에서 한 줄씩 발췌했습니다. 손을 뗄 때는 해당 장면에 설정한 음량으로 복귀합니다.

</details>

## 픽셀 작업실에 숨은 세 가지 프로젝트

### <img src="./daram.png" width="28" height="28" align="absmiddle" alt=""> [AI 운영 대타, 다람](https://github.com/CHANGYUB/Hateslop-mini-Hackathon)

**“워크숍을 온라인으로 바꿔 줘. 시간은 그대로.”**<br>
어느 워크숍인지 둘 이상이 후보로 남으면 먼저 확인합니다. 행사가 정해지면 관련 자료를 찾고 행사 ID로 연결된 지출을 모읍니다.

`TypeScript`　`React`　`Node.js`　[행사 후보 선택과 자료 검색 ↗](https://github.com/CHANGYUB/Hateslop-mini-Hackathon/blob/57acaf4b3bcd86e155e3347bb40618d0cd373a79/src/shared/opsLogic.ts#L404-L502)

### <img src="./dates.png" width="28" height="28" align="absmiddle" alt=""> [아티스트 캘린더](https://github.com/CHANGYUB/boktathon)

**공연 날짜 옆에 무엇을 적어 두고 싶을까?**<br>
예매 시간과 준비물을 날짜별로 기록하는 팀 프로젝트입니다. 같은 브라우저에서 날짜를 다시 열면 저장한 메모가 나타납니다.

`React`　`localStorage`　[선택한 날짜로 메모 저장·복원 ↗](https://github.com/CHANGYUB/boktathon/blob/a4cc397b0c0e9fec8b855061ab04cbeee2b6df3c/frontend/src/components/SchedulePage.js#L92-L114)

### <img src="./arm.png" width="28" height="28" align="absmiddle" alt=""> [로봇 팔 시뮬레이터](https://github.com/CHANGYUB/robotarm)

**관절 하나를 움직이면 손끝은 어디로 갈까?**<br>
좌우 방향키로 세 번째 관절을 돌려 봅니다. 각 관절의 회전과 이동을 차례로 적용하면 끝에 달린 집게의 두 갈래도 함께 움직입니다.

`Python`　`Pygame`　`NumPy`　[관절과 집게의 좌표 계산 ↗](https://github.com/CHANGYUB/robotarm/blob/12e7ae21922685dda28b9aac4d9a8f12a518ec6c/README.md?plain=1#L86-L124)

## 지도에서 시작한 실험

### [ajaojo](https://github.com/CHANGYUB/ajaojo)　·　멋쟁이사자처럼

**가게와 주변 이벤트를 한 번에 찾을 수 있을까?**<br>
장소와 행사를 하나의 검색 목록으로 묶었습니다. 시연용 데이터에서 이름, 카테고리, 소개 문구 중 하나에 검색어가 들어 있으면 결과에 표시합니다.

`React`　`JavaScript`　`styled-components`　[검색 데이터 구성과 필터 ↗](https://github.com/CHANGYUB/ajaojo/blob/539b6e2ee81cea86b2dd5b8bd709c1591d8d507b/src/pages/Home.jsx#L16-L60)

<details>
<summary>코드 보기　·　세 필드에서 검색하기</summary>

```js
const results = searchableData.filter(item =>
  item.name.toLowerCase().includes(term.toLowerCase()) ||
  item.category.toLowerCase().includes(term.toLowerCase()) ||
  (item.description && item.description.toLowerCase().includes(term.toLowerCase()))
);
```

</details>
