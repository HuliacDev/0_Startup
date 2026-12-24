# HANDOFF

Claude가 Antigravity(agy)와 리뷰 서브에이전트에 맡긴 검증 기록. 새 항목을 맨 위에 추가한다. 항목 형식은 공통 스킬 `handoff` 를 따른다.

---

### [2026-12-24 18:55] Claude · Template 26.12.24-2 반영 (chore/template-26.12.24-2)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 ad86253(26.12.24-1) → fce2c8c(26.12.24-2). 큰 이미지를 처음 띄울 때의 멈칫과 영상을 앞으로 건너뛸 때의 지연을 줄인 버전. Breaking(`UIManager.ReadSpriteBytesAsync` → `LoadTextureAsync`)은 재정의한 곳이 없어 해당 없음. 새 설정 키 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. Player Settings Version 은 이미 26.12.24.
- 검증: lock만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #139).

### [2026-12-24 18:00] Claude · Template 26.12.24-1 반영, 타이틀 패널 추가 (chore/template-26.12.24-1)
- 요청: 대기화면에서 `move_idle_timeout` 로그가 나가지 않게 하는 기능을 새 프로젝트 틀에도 미리 적용.
- 변경: packages-lock.json 고정 커밋 55c9ddf(26.12.21-8) → ad86253(26.12.24-1). 첫 씬 `0_Idle` 에 `Canvas/TitlePanel`(빈 패널, `IdleScreen`)을 넣고 README에 쓰는 법을 적음.
- Claude 확인: Unity 배치로 새 커밋 고정과 컴파일 오류 0 확인. `resetTime` 을 3초로 잠시 줄여 Play해, 타이틀에서 9초 동안 타임아웃이 없고, 패널을 끄면 3초 뒤 타임아웃되어 첫 화면으로 돌아와 다시 멈추는 것을 로그로 확인(설정값은 되돌림).
- 검증: 씬에 빈 패널만 더해 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #138).

### [2026-12-17 12:20] Claude · Template 26.12.17-2 반영 (chore/template-26.12.17-2)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 f3c0cde(26.12.17-1) → f450e1e(26.12.17-2). 영상 재생기(`MediaPlayer`·`MediaPlaylist`) 소리가 씬에 `SoundManager` 가 있으면 기본 `Video` 카테고리의 볼륨·출력 장치를 따름(옵션 패널 Sound 서브 탭에 Video 줄이 생김). 이 저장소의 씬은 `MediaPlayer`·`SoundManager` 를 쓰지 않아 고칠 곳 없음, Settings.json 새 키 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. Player Settings Version 은 이미 26.12.17.
- 검증: lock만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #126).

### [2026-12-17 10:40] Claude · Template 26.12.17-1 반영 (chore/template-26.12.17-1)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 9a7da29(26.12.14-1) → f3c0cde(26.12.17-1). Settings.json 에 전체 볼륨 `masterVolume`·카테고리별 볼륨과 출력 장치 `soundCategories`·`sounds[].category` 를 쓸 수 있고(생략하면 지금과 같음), 옵션 패널 Settings 탭이 역할별 서브 탭으로 나뉨. Breaking(`SoundManager` AudioSource가 자식 오브젝트로, `SettingsTab` 항목은 Project 서브 탭)은 이 저장소 코드에 쓰는 곳이 없어 해당 없음. 새 DLL `HuliacAudio.dll` 이 들어오므로 이 프로젝트를 Editor로 열어 둔 PC는 다시 켬.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. 런타임 코드가 바뀌어 Player Settings Version 26.12.17.
- 검증: lock·버전만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #125).

### [2026-12-14 12:30] Claude · Template 26.12.14-1 반영 (chore/template-26.12.14-1)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 9513833(26.12.13-2) → 9a7da29(26.12.14-1). 옵션 패널 증감·슬라이더 값이 보이는 자릿수로 반올림돼 저장됨. 이 저장소는 `AddStepper`·`AddSlider` 를 직접 쓰지 않아 Breaking(step 0.01 미만) 해당 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. 런타임 코드가 바뀌어 Player Settings Version 26.12.14.
- 검증: lock·버전만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #124).

### [2026-12-13 10:50] Claude · Template 26.12.13-2 반영 (chore/template-26.12.13-2)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 e8ed772(26.12.13-1) → 9513833(26.12.13-2). Preferences > HuliacDev Build 에 임시 빌드 폴더 칸(비우면 %TEMP%). 이 PC에 남아 있던 추적되지 않는 `Assets/StreamingAssets/ShutdownScheduleEditor.exe`(+meta)와 예전 `Build/` 안의 종료 스케줄러 파일은 사용자 요청으로 휴지통으로 보냄(git 변경 없음).
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. 에디터 설정만 바뀌어 Player Settings Version 은 그대로.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #123).

### [2026-12-13 09:20] Claude · Template 26.12.13-1 반영 (chore/template-26.12.13-1)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 5c0154b(26.12.12-7) → e8ed772(26.12.13-1). `Build > Windows Build` 가 보관·복사할 곳이 있으면 임시 폴더에서 빌드하고 끝나면 지움(프로젝트 루트에 `Build/` 가 남지 않음).
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. 에디터 메뉴만 바뀌어 빌드 결과에 영향이 없으므로 Player Settings Version 은 그대로.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #122).

### [2026-12-12 16:55] Claude · Template 26.12.12-7 반영 (chore/template-26.12.12-7)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 2c02609(26.12.12-6) → 5c0154b(26.12.12-7). `ApiManagerBase` 의 idle·외부 API 로그 메서드가 대기열에 넣고 바로 돌아옴(로그 서버가 503이거나 응답하지 않아도 호출한 쪽이 멈추지 않음, 호출 순서대로 전송).
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0. 이 저장소 코드에는 바뀐 로그 메서드·`wantsToQuit` 처리기를 쓰는 곳이 없음.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #121).

### [2026-12-12 14:50] Claude · Template 26.12.12-6 반영 (chore/template-26.12.12-6)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 3bac8b0(26.12.12-5) → 2c02609(26.12.12-6). 켜진 적 없이 파괴된 영상 재생기 정리, 컴포넌트가 꺼진 채 오브젝트를 껐다 켜도 Unity 백엔드가 다시 준비.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #120).

### [2026-12-12 14:20] Claude · Template 26.12.12-5 반영 (chore/template-26.12.12-5)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 dd97e9f(26.12.12-4) → 3bac8b0(26.12.12-5). 컴포넌트만 꺼진 Unity 백엔드 영상도 열기 시간 제한을 셈, 켜진 적 없는 재생 목록이 여는 중 파괴돼도 예외 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #119).

### [2026-12-12 13:05] Claude · Template 26.12.12-4 반영 (chore/template-26.12.12-4)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 a39ab9b(26.12.12-3) → dd97e9f(26.12.12-4). 재생기가 꺼져 있는 동안 영상 열기 시간 제한을 세지 않음, 여는 중 파괴되면 예외 없이 false.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #118).

### [2026-12-12 03:58] Claude · Template 26.12.12-3 반영 (chore/template-26.12.12-3)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 23e21cf(26.12.12-2) → a39ab9b(26.12.12-3). Unity 백엔드 영상을 껐다 켜면 멈추던 것과, Unity 백엔드 영상을 닫은 직후 FFmpeg 백엔드를 처음 열면 Editor가 꺼지던 것 수정.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #117).

### [2026-12-12 02:30] Claude · Template 26.12.12-2 반영 (chore/template-26.12.12-2)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 d164b5a(26.12.12-1) → 23e21cf(26.12.12-2). Unity 백엔드로 연 영상이 첫 그림 전에 검게 보이던 것 수정.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #116).

### [2026-12-12 02:17] Claude · Template 패키지 26.12.12-1 반영 (chore/template-26.12.12-1)
- 변경: packages-lock.json 고정 커밋 e9b32f1(26.12.8-3) → d164b5a(26.12.12-1), Player Settings Version 26.12.12. 깨지는 변경과 설정 키 변경 없음.
- Claude 확인: Unity 배치로 새 커밋 고정, 컴파일 오류 0. 머지 전 같은 Template 코드를 이 저장소의 사본에서 PlayMode 전체 329/329로 확인함.
- 대신 검증: 잠금 파일과 버전만 바뀌어 따로 리뷰하지 않음. Template 쪽 리뷰 기록은 Template 저장소의 HANDOFF에 있음.

### [2026-12-08 12:00] Claude · Template 26.12.8-3 반영 (chore/template-26.12.8-3)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 e83e655(26.12.8-2) → e9b32f1(26.12.8-3). 옵션 패널 Settings 탭의 `apiUrl` 을 글자 칸으로 고침.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #114).

### [2026-12-08 12:10] Claude · Template 26.12.8-2 반영 (chore/template-26.12.8-2)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 24c4919(26.12.8-1) → e83e655(26.12.8-2). 옵션 패널 탭에 글자 입력 칸(`AddInput`)·가린 키 칸(`AddSecretInput`)·그림 미리보기(`AddPreview`)를 넣을 수 있고, 글자를 적는 중에는 D·I·M·F·O 단축키를 쓰지 않음(`TextInputFocus`). 이 저장소 코드는 고칠 것 없음. Player Settings Version 26.12.8(지난 반영에서 올리지 않았던 것).
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #113).

### [2026-12-08 11:00] Claude · Template 26.12.8-1 반영 (chore/template-26.12.8-1)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 245d5d9(26.12.7-6) → 24c4919(26.12.8-1). 옵션 패널 프로젝트 탭에 서브 탭(`OptionsTab.AddSubTab`)을 넣을 수 있고, 탭이 많으면 탭 줄을 좌우로 넘김. 이 저장소 코드는 고칠 것 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #112).

### [2026-12-07 20:20] Claude · Template 26.12.7-6 반영 (chore/template-26.12.7-6)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 ef9e1c3(26.12.7-5) → 245d5d9(26.12.7-6). 옵션 패널 증감 항목의 숫자를 눌러 키보드로 직접 입력할 수 있게 됨. 이 저장소 코드는 고칠 것 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #111).

### [2026-12-07 19:10] Claude · Template 26.12.7-5 반영 (chore/template-26.12.7-5)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 d09d03f(26.12.7-4) → ef9e1c3(26.12.7-5). 운영자가 `O` 키로 여는 옵션 패널(Settings.json 값 편집 뒤 저장·재시작, 프로젝트는 `GameManagerBase.ConfigureOptions` 로 탭·항목 추가)이 들어옴. 이 저장소 코드는 `O` 키를 쓰지 않아 고칠 것 없음.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #110).

### [2026-12-07 18:00] Claude · Template 26.12.7-4 반영 (chore/template-26.12.7-4)
- 요청: Template 을 고친 뒤에는 늘 이 저장소의 Template 버전도 올려 push.
- 변경: packages-lock.json 고정 커밋 ef0fce0(26.12.7-3) → d09d03f(26.12.7-4). Editor를 켠 채 패키지를 갱신하면 FFmpeg 백엔드 영상이 `Open timed out` 으로 실패하던 것을 열자마자 "Restart the Editor" 오류로 알리는 수정이 들어옴. Breaking·설정 키 변경 없음. Player Settings Version은 이미 26.12.7.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #109).

### [2026-12-07 13:44] Claude · Template 26.12.7-3 반영 (chore/template-26.12.7-3)
- 요청: "startup만 템플릿 업데이트 하고 푸시해".
- 변경: packages-lock.json 고정 커밋 973ed9a(26.12.7-2) → ef0fce0(26.12.7-3). Reporter 스크롤바가 보이지 않던 것(스킨의 텍스처 참조 끊김) 수정이 들어옴. Breaking·설정 키 변경 없음. Player Settings Version은 이미 26.12.7.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0, 받은 패키지의 스킨이 새 GUID를 가리킴.
- 검증: lock 만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰는 Template PR #108).

### [2026-12-07 10:15] Claude · Template 26.12.7-2 반영 (chore/template-26.12.7-2)
- 요청: 새 Template(26.12.7-2)을 프로젝트에 반영.
- 변경: packages-lock.json 고정 커밋 3e911bd(26.12.6-14) → 973ed9a(26.12.7-2). `ArduinoManager` 수신 줄 유실·`Send` 메인 스레드 멈춤·`RebootDeviceAsync` 리셋 수정이 들어옴. Breaking·설정 키 변경 없음. Player Settings Version 26.12.7.
- Claude 확인: Unity 배치로 새 커밋 고정 확인, 컴파일 오류 0.
- 검증: lock 과 버전만 바뀌어 따로 리뷰하지 않음(패키지 쪽 리뷰와 보드 확인은 Template PR #106·#107).

### [2026-12-06 19:43] Claude · Template 26.12.6-14로 올림 (chore/template-26.12.6-14)
- 요청: "Startup도 템플릿 버전 올려서 푸시하고".
- 변경: `packages-lock.json` 고정 커밋 14a4f2e(26.12.6-9) → 3e911bd(26.12.6-14). `Settings.json` 에 새 키 `useHardwareDecoding`(false) 추가, README 설정 파일 줄에 영상 하드웨어 디코딩 추가.
- Claude 확인: 그 사이 Breaking(`FadeManager.FadeOutAsync`·`FadeInAsync` 반환형)은 0_Startup 코드가 쓰지 않음(코드 검색). 새 커밋으로 고정한 뒤 배치 컴파일 오류 0. Template 쪽 변경의 리뷰·테스트는 Template PR(#102~#105)에 있음. lock·설정 한 줄·README 한 줄이라 따로 리뷰를 맡기지 않음.
- 남은 것: 네이티브 DLL 이 바뀌어(버전 5) 열려 있던 Editor 는 다시 켜야 함.

### [2026-12-06 12:30] Claude · Template 26.12.6-9로 올림 (chore/template-26.12.6-9)
- 요청: "startup 프로젝트도 템플릿 버전 높여서 푸시해".
- 변경: `packages-lock.json` 고정 커밋 fdd3352(26.12.3-2) → 14a4f2e(26.12.6-9). README 공통 코드 줄의 "Video 매니저"를 영상 재생기(`MediaPlayer`·`MediaPlaylist`)로 바꿈(`VideoManager` 는 26.12.6-7에서 지워짐). Player Settings Version 26.12.3 → 26.12.6.
- Claude 확인: 그 사이 Breaking(`VideoManager` 제거, `Movie*` → `Media*`, `UIManager.SetVideo` 변경)은 0_Startup 코드·씬이 쓰지 않음(코드 검색, 옛 스크립트 GUID 씬 검색). lock 항목을 지우고 batchmode로 열어 새 커밋으로 받고 컴파일 오류 없음 확인. 바뀐 것이 lock·문구·버전뿐이라 리뷰는 맡기지 않음.
- 남은 것: 추적되지 않는 `Assets/StreamingAssets/ShutdownScheduleEditor.exe`(2026-09, 약 160MB, 예전 종료 스케줄러 빌드 결과)가 남아 있어 지우지 않고 둠.

### [2026-12-03 15:20] Claude → Antigravity · Template 26.12.3-2로 올림 (chore/template-26.12.3-2)
- 요청: Template에 넣은 `M` 키 커서 상태 표시(HuliacDev/Template#91)를 0_Startup에도 반영.
- 변경: Template 고정 커밋 58e874d(26.12.3-1) → fdd3352(26.12.3-2). README 단축키 줄의 `M` 설명에 상태 표시를 적음. bundleVersion은 이미 26.12.3.
- Claude 확인: lock 항목을 지우고 batchmode로 열어 다시 받음 → hash가 Template main(fdd3352)과 같음, 컴파일 오류 없음. 같은 코드로 Template 쪽 PlayMode 테스트 13/13 통과(이 저장소를 로컬 패키지로 바꿔 돌림). 프로젝트 테스트는 없음. 실제 빌드에서 `M` 키를 눌러 보지는 않음.
- agy gemini-4-neon-high (문서·lock 1묶음): README 문구가 Template CHANGELOG와 맞고 같은 줄 형식과 어울림, 프로젝트 이름·개인 경로 없음, lock 변경은 Template hash 한 줄이고 Breaking 없음 → 통과

### [2026-12-03 14:25] Claude → Antigravity + 서브에이전트 · 종료 스케줄러 걷어내기 (chore/remove-shutdown-scheduler)
- 요청: Template 26.12.3-1에서 종료 스케줄러를 지웠으므로(PC 예약 종료는 Huliac Remote가 맡음) 0_Startup에서도 흔적을 걷어냄.
- 변경: Template 고정 커밋 e54925e(26.11.26-1 직전) → 801b161(26.12.3-1). `GameLifetimeScope.prefab` 에서 ShutdownScheduler 자식 오브젝트 삭제, `StreamingAssets/ShutdownSettings.json` 삭제, README·`.gitignore` 의 예약 종료·편집 도구 설명 삭제, bundleVersion 26.12.3.
- Claude 확인: Unity MCP(HTTP 8080)로 강제 새로 고침 → lock이 801b161로 고정, 콘솔 오류 없음. Play 모드에서 오류·경고 없이 매니저 초기화 로그 확인. 프로젝트 테스트는 없음.
- 서브에이전트 (프리팹·패키지 1묶음): 프리팹 fileID 참조 무결성·지운 스크립트 guid 남은 참조 없음, lock 변경은 Template hash 한 줄 → 통과
- agy gemini-4-neon-high (문서 1묶음):
  - 지운 기능 설명·깨진 링크 → 지적: README 기술 스택에 '자동 종료'가 남음 → 고침. 재확인 통과
  - 바뀐 문장 정확성, 프로젝트 이름·개인 경로 없음 → 통과
- 남은 것: 로컬 `StreamingAssets/ShutdownScheduleEditor.exe`(git 제외 파일)는 휴지통으로 보냄. Template `.gitignore` 공통 부분을 이 저장소에 맞추는 일은 Template 쪽에서 따로 함.

### [2026-12-01 15:25] Claude → Antigravity · .gitignore에 IDE·OS 생성 파일 추가 (chore/gitignore-ide-os-files)
- 요청: Rider 외 IDE·OS가 만드는 파일 중 빠진 것을 .gitignore에 넣기.
- 변경: `.vscode/`, `*.code-workspace`, `.cursor/`, `.cursorignore`, `.windsurf/` 와 OS 생성 파일(`[Tt]humbs.db`, `[Dd]esktop.ini`, `.DS_Store`) 추가.
- Claude 확인: `git ls-files -ci --exclude-standard` 로 0_Startup에서 새로 무시되는 추적 파일 0. `git check-ignore --no-index` 로 하위 경로·디렉터리 패턴 동작 확인.
- agy (gemini-4-neon-high, 1묶음):
  - 패턴 문법(디렉터리·대소문자) → 지적: `Thumbs.db` 가 대소문자 구분 환경에서 소문자를 놓침 → 고침(`[Tt]humbs.db`)
  - Unity 커밋 대상(Assets·.meta·ProjectSettings·Packages·`.vsconfig`) 오무시 위험 → 통과

### [2026-11-30 16:14] Claude → Antigravity · CHANGELOG.md를 새 프로젝트용 빈 틀로 (chore/changelog-empty-template)
- 요청: TODO처럼 CHANGELOG도 새 프로젝트가 쓸 수 있게 비워 두기.
- 변경: CHANGELOG.md 날짜 섹션 삭제(머리말과 `## [Unreleased]` 만 남김), README 복사 목록에 CHANGELOG.md 추가(여덟 개 → 아홉 개). 0_Startup 자체 변경은 CHANGELOG 대신 커밋·PR·이 파일로 남긴다(공통 규칙 예외로 추가).
- Claude 확인: 남은 CHANGELOG.md가 changelog 스킬의 새 파일 틀(머리말 + `[Unreleased]`)과 같은 구성인지 확인.
- agy (gemini-4-argon-high, 1묶음):
  - 빈 틀 형식·삭제 범위, README 복사 목록 일관성 → 통과

### [2026-11-30 16:10] Claude → Antigravity · TODO.md를 새 프로젝트용 빈 틀로 (chore/todo-empty-template)
- 요청: 0_Startup의 TODO는 앞으로 새로 만들 프로젝트의 할 일을 적도록 비워 두기.
- 변경: TODO.md 완료 항목 삭제(머리 안내와 세 칸만 남김), README 복사 목록에 TODO.md 추가(일곱 개 → 여덟 개). 0_Startup 자체 작업은 TODO 대신 커밋·PR·이 파일로 남긴다(공통 규칙 예외로 추가).
- Claude 확인: 남은 TODO.md 11줄이 머리 안내와 세 칸뿐인지, README에 다른 복사 안내가 없는지 확인.
- agy (gemini-4-argon-high, 1묶음):
  - 빈 틀 구성·삭제 범위, README 복사 목록 일관성 → 통과

### [2026-11-30 15:42] Claude → Antigravity · .gitattributes 100MB 초과만 LFS (chore/lfs-over-100mb-only)
- 요청: LFS 무료 한도 때문에 100MB 넘는 파일만 LFS로 올리고 나머지는 일반 git으로.
- 변경: 확장자 규칙 72개를 `lfs` → `binary`, 100MB 초과 파일은 경로로 파일 끝에 추가하라는 주석, LFS 시절 서드파티 `!filter` 예외와 DLL 주석 삭제, README 한 줄 수정.
- Claude 확인: 템플릿의 LFS 파일 0개, 새 clone 뒤 status 0, `*.png` 의 filter 속성 없음.
- agy (gemini-4-argon-high, 1묶음):
  - binary 규칙 문법·줄바꿈 → 통과
  - 매크로·예외 규칙·문구 → 지적: 서드파티 `!filter binary` 6줄이 중복이고 나중의 `<path> lfs` 를 무효로 할 수 있음, DLL 주석이 옛 기준 → 고침, 재검증(11-30) 통과

### [2026-11-24 13:00] Claude → Antigravity + 서브에이전트 · HuliacDev Template 26.11.24-1 반영 (chore/template-26.11.24-1)
- 요청: 0_Startup의 Template을 26.11.24-1로 올리기.
- 변경: `packages-lock.json` 고정 커밋 4725077 → e54925e(26.11.24-1), Player Settings Version 26.11.24, TODO. Breaking·설정 키 변경 없음. 영상 반복을 쓰는 코드가 없어 관람객·운영자에게 보이는 변화가 없으므로 CHANGELOG는 그대로.
- Claude 확인: 배치 모드로 열어 git에서 받은 고정 커밋이 Template main과 같고 컴파일 오류·경고 0, 바뀐 파일은 lock 한 줄. 플레이 모드·테스트는 돌리지 않음.
- 교차 검증: 코드는 Template PR #87에서 agy·서브에이전트 교차 검증과 `/code-review` high 지적 5건 반영 후 재리뷰 통과. 0_Startup은 lock·Version·문서만 바뀌어 따로 리뷰하지 않음.
- 남은 것: `RootLifetimeScope` 가 자동으로 뜨는 이 프로젝트에서 Template 전체 PlayMode 테스트를 돌리면 기존 로그 테스트 1건이 실패함(Template TODO).

### [2026-11-19 00:23] Claude → Antigravity + 서브에이전트 · HuliacDev Template 26.11.19-1 반영 (main)
- 요청: `F` 키 표시의 ON 초록·OFF 빨강, 감시가 다시 켠 앱이 클릭 전까지 키 입력을 받지 못하는 문제 수정.
- 변경: `packages-lock.json` 고정 커밋 fd662de → 4725077(26.11.19-1). Player Settings Version 26.11.19(Editor에서 저장해 빌드가 남긴 Preloaded Assets의 입력 액션 항목도 함께 정리됨). CHANGELOG·TODO.
- Claude 확인: 프로젝트 사본으로 로컬 Template PlayMode 191/191, Windows 플레이어 스크립트 컴파일 오류 0. 사본을 배치 모드로 열어 Template을 git에서 받아 lock 생성(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0.
- 교차 검증: 코드는 Template PR #86에서 agy·서브에이전트 교차 검증과 `/code-review` high 지적 6건 반영 후 재리뷰 통과. 0_Startup은 lock·Version·문서만 바뀌어 따로 리뷰하지 않음.
- 사용자 실기 확인(두 모니터, 검증 사본에 2번 모니터를 켜는 임시 스크립트를 넣은 테스트 빌드): 감시가 다시 켠 앱이 1초에 감지·3초 뒤 포그라운드를 되찾아 클릭 없이 `D` 키가 들음, 2번 모니터 창을 클릭해도 `D` 키가 들음(Unity 포커스 이탈 없음). `F` 키 표시 색 확인.
- 남은 것: 없음.

### [2026-11-18 23:51] Claude → Antigravity + 서브에이전트 · HuliacDev Template 26.11.18-5 반영, 응답 없음 판정 키 되돌림 (chore/template-26.11.18-5)
- 요청: `autoRestartSeconds` 를 원래 이름 `hangRestartSeconds` 로 되돌리기(기본 30초 유지). `alwaysOnTop: true` 는 사용자가 바꾼 값으로, 사용자 확인을 받아 따로 커밋.
- 변경: `packages-lock.json` 고정 커밋 3da57e4 → fd662de(26.11.18-5). `Settings.json`·README·CHANGELOG의 키를 `hangRestartSeconds` 로.
- Claude 확인: 프로젝트 사본(되돌린 Settings.json 포함)으로 로컬 Template PlayMode 190/190, 사본을 배치 모드로 열어 Template을 git에서 받아 lock 생성(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0.
- 교차 검증: Template PR #85 묶음에 0_Startup 파일을 함께 넣어 agy·서브에이전트 모두 통과. 둘 다 `alwaysOnTop` 변경을 짚어 사용자에게 확인함.
- 남은 것: 없음.

### [2026-11-18 23:20] Claude → Antigravity + 서브에이전트 · HuliacDev Template 26.11.18-4 반영과 README 갱신 (chore/template-26.11.18-4)
- 요청: 0_Startup의 Template을 최신으로 올리고, README를 0_Startup에 맞게 갱신. 응답 없음 판정을 30초로, 키는 `autoRestartSeconds` 로.
- 변경: `packages-lock.json` 고정 커밋 6b950a6 → 3da57e4(26.11.18-4). `Settings.json` `autoRestart` 를 `"autoRestartSeconds": 30` 으로. README에 Alt+F4 재시작·`F` 키 표시(ON/OFF와 감시 상태)·숨은 종료 버튼 없음·서버 로그 문구·예약 종료 편집 도구 다시 빌드 안내, 응답 없음 30초. CHANGELOG(2026-11-18) 갱신.
- Claude 확인: 프로젝트 사본(새 Settings.json 포함)을 배치 모드로 열어 Template을 git에서 받아 lock을 만듦(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0. 같은 사본에서 로컬 Template으로 PlayMode 191/191.
- agy (gemini-4-argon-high): README 문구와 코드·링크 앵커 → 통과. Settings.json·README의 30초·새 키는 Template PR #84 교차 검증(agy + 서브에이전트) 묶음에 함께 넣어 둘 다 통과.
- 남은 것: 열려 있는 Editor는 다음에 포커스를 받을 때 새 패키지를 받음. 실제 빌드에서 Alt+F4·`F` 키 동작은 확인하지 않음.

### [2026-11-18 22:41] Claude · HuliacDev Template 26.11.18-3 반영 (main)
- 요청: `F` 키 표시에서 포커스 줄과 감시 줄이 각각 한 줄에 들어오게.
- 변경: `packages-lock.json` 고정 커밋 e8a306b → 6b950a6(26.11.18-3), CHANGELOG·TODO 갱신. 프로젝트 코드·설정 변경 없음.
- Claude 확인: 프로젝트 사본을 배치 모드로 열어 Template을 git에서 받아 lock을 만듦(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0. Template 검증(PlayMode 190/190, agy + 서브에이전트)은 Template `docs/agents/HANDOFF.md` 에 있음.
- 검토자: lock 한 줄만 바뀌어 별도 리뷰는 생략.
- 남은 것: 실제 해상도별 표시는 확인하지 않음.

### [2026-11-18 22:08] Claude · HuliacDev Template 26.11.18-2 반영 (main)
- 요청: `F` 키를 눌렀을 때 문구에 watchdog 관련 내용 추가.
- 변경: `packages-lock.json` 고정 커밋 b741851 → e8a306b(26.11.18-2), CHANGELOG·TODO 갱신. 프로젝트 코드·설정 변경 없음.
- Claude 확인: 프로젝트 사본을 배치 모드로 열어 Template을 git에서 받아 lock을 만듦(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0. Template 검증(PlayMode 189/189, agy + 서브에이전트 교차 검증)은 Template `docs/agents/HANDOFF.md` 에 있음.
- 검토자: lock 한 줄만 바뀌어 별도 리뷰는 생략(공통 규칙의 패키지 업데이트 기준).
- 남은 것: 실제 Windows 빌드에서 표시는 확인하지 않음.

### [2026-11-18 21:41] Claude → Antigravity · HuliacDev Template 26.11.18-1 반영 (main)
- 요청: Template에서 숨은 종료 버튼을 빼고, Alt+F4로 끈 앱도 자동 재시작(`F` 키로 함께 끄고 켬)하며 시작·종료 로그 문구를 바꾼 뒤 0_Startup을 다시 git 참조로 되돌리기.
- 변경: `packages-lock.json` 고정 커밋 9f34e0c → b741851(26.11.18-1). `Settings.json` 에서 `closeSetting` 삭제. README의 설정 파일·자동 재시작·단축키 설명과 CHANGELOG 갱신. Template 작업 중에는 manifest를 `file:../../Template`·`testables` 로 바꿨다가 원래대로 되돌림.
- Claude 확인: 열려 있는 Editor를 건드리지 않도록 프로젝트 사본을 배치 모드로 열어 Template을 git에서 받고 lock을 만듦(고정 커밋이 머지 커밋과 같음), 컴파일 오류 0. 그 lock을 0_Startup에 옮김. Template 검증 결과(PlayMode 187/187, 교차 리뷰)는 Template `docs/agents/HANDOFF.md` 에 있음.
- agy (gemini-4-argon-high): `Settings.json` 유효성·lock 한 줄 변경, README·CHANGELOG·TODO 문구와 형식 → 통과
- 남은 것: 열려 있는 Editor는 다음에 포커스를 받을 때 새 패키지를 받아 컴파일함. 실제 빌드에서 Alt+F4 재시작·`F` 키 표시는 확인하지 않음.

### [2026-11-18 15:41] Claude → Antigravity + 서브에이전트 · Unity Cloud 연결 값 비우기 (chore/clear-cloud-project-link)
- 요청: 프로젝트 설정에 든 조직 ID를 새 프로젝트가 물려받지 않게 비우기.
- 변경: ProjectSettings.asset 의 `cloudProjectId`·`projectName`·`organizationId` 를 Unity 빈 문자열 형식(`key: `)으로 비움, Version 26.11.18.
- Claude 확인: 배치 모드로 열고 닫아 return code 0, error CS 0, 설정 파일이 다시 쓰이지 않음. 다른 추적 파일에 옛 값 없음(git grep). Template 패키지 코드는 이 값을 쓰지 않고, Addressables는 CCD에서만 쓰는데 이 프로젝트에는 Addressables 설정이 없음.
- 교차 검증 (agy gemini-4-argon-high + 서브에이전트, 1묶음):
  - 빈 값 형식·다른 줄 변경 없음, bundleVersion 규칙 → 둘 다 통과
  - 비웠을 때 영향(cloudEnabled 0, UnityConnectSettings 서비스 모두 꺼짐, 서비스 패키지·사용 코드 없음) → 둘 다 통과
  - agy는 첫 요청이 5분 시간 제한에 걸려 빈 결과 → 항목을 둘로 쪼개 다시 맡겨 통과
- 서브에이전트 (1묶음):
  - 재검증(11-18): 머지 전 문서 묶음(TODO·HANDOFF의 개인 정보·설정 diff와 사실 일치·형식) → 통과
- 남은 것: 옛 값은 git 기록에 남음(비밀값이 아니라 기록은 다시 쓰지 않음). 배치 모드는 로그인 없이 열려, 로그인한 Editor에서 열 때 다시 채워지지 않는지는 확인하지 않음.

### [2026-11-03 12:35] Claude → Antigravity + 서브에이전트 · 회사 기술 문서 10장 기준 맞추기 (chore/bible-folder-structure)
- 요청: 폴더 구조를 Assets/_Project 기준으로 옮기고, 새 프로젝트용 README 틀을 두고, 자동 재시작·Build 메뉴가 들어간 Template으로 올리기.
- 변경: Scenes·Scripts·Prefabs·Input·Settings와 루트 설정 에셋 2개를 Assets/_Project 아래로(Unity 안에서 이동), 빈 UI 폴더 삭제, Art·Audio·Video에 .gitkeep. `README.project.md` 추가와 README·CLAUDE.md 틀 갱신. Template 26.11.3-2와 NuGet 의존성 업데이트, Settings.json `autoRestart` 켬, Version 26.11.3.
- Claude 확인: 이동 뒤 GUID 유지(이름 바꾸기 R100), VContainer Root Lifetime Scope·Preloaded Assets·Graphics·Quality·URP Global Settings·전역 입력 액션·빌드 씬이 새 경로를 가리킴, 콘솔 오류 0, Windows 빌드 성공(이동 직후, 패키지 업데이트 뒤 각 1번, 빌드 부산물은 되돌림). UPM ZLogger.Unity 2.6.0 + NuGet ZLogger 2.5.10 조합은 로거 생성은 됐지만 README의 지원 조합에 맞춰 둘 다 2.6.0으로 올림.
- 교차 검증 (agy gemini-4-argon-high + 서브에이전트, 1묶음):
  - 폴더 이동(GUID·설정 참조·고아 .meta·그대로 둘 폴더·생성 코드 변경 범위) → 둘 다 통과
- 서브에이전트 (1묶음):
  - 문서·설정 → 지적(낮음): 재시작 간격이 최대 10분까지 늘어난다는 설명 없음, 강제 종료 뒤 다시 켜지는 점을 Breaking에 적지 않음, UPM·NuGet ZLogger 짝이 어긋남 → 모두 고침
- agy (gemini-4-argon-high, 1묶음): 문서·설정 최종본 → 지적(낮음): README의 Build 메뉴 설명에 복사 폴더를 비우고 최신만 둔다는 말이 없음 → 고침. 설정 JSON·패키지 버전 짝·개인 경로 → 통과
- 남은 것: 사용자가 NuGet 창의 Update All로 올린 결과는 `etc: 사용자 변경` 커밋으로 따로 남김(의존성 3개가 내려간 상태였고, 이어서 메뉴로 다시 올림).

### [2026-10-16 10:59] Claude → Antigravity · HuliacDev Template 26.10.16-1 업데이트 (main)
- 요청: Template을 최신으로 올리고, 바뀐 내용과 이 프로젝트에 걸리는 것이 있는지 확인.
- 변경: packages-lock.json 고정 커밋 1c5e127(26.10.12-1) → a036657(26.10.16-1, 항상 위 옵션 `alwaysOnTop`). Settings.json에 `"alwaysOnTop": false` 추가, bundleVersion 26.10.16, CHANGELOG에 10-12·10-16 운영자 영향 항목 추가.
- Claude 확인: 배치 모드로 a03665700c 패키지 받기·스크립트 컴파일, error CS 0, return code 0. 프로젝트 코드는 `ConfigureWindowFocus`·`ConfigureProjectMessageBrokers`·`GetTextWithRetryAsync` 를 override·호출하지 않음.
- agy (gemini-3.8-flash-high, 2묶음):
  - 프로젝트 코드와 바뀐 Template API 충돌, Settings.json 키 이름·기본 동작 → 통과
  - CHANGELOG 사실 일치, 배치 모드 로그, lock 해시·bundleVersion·README → 통과(로그 근거 줄 440·866 직접 확인)
