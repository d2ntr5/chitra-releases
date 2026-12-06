# Chitra 개인정보 처리방침

시행일: 2026-12-06

Chitra(맥 동영상 플레이어)는 **개인정보를 수집하지 않습니다.** 개발자에게 오는 데이터가 없고, 분석 도구 · 광고 · 오류 보고 · 원격 설정이 없습니다.

## 다루는 데이터와 저장 위치

| 데이터 | 쓰는 곳 | 저장 위치 | 밖으로 보냄 |
|---|---|---|---|
| 연 영상 · 자막 파일 | 재생 | 읽기만 함(영상은 바꾸지 않음. 번역 자막만 설정대로 영상 옆에 새로 만듦) | 아니요 |
| 목록 · 이어 보기 위치 · 본 회차 · 시리즈별 소리/자막 언어 · 오프닝 구간 | 다음에 이어서 보기 | 이 Mac의 앱 설정 | 아니요 |
| 허용한 폴더(App Store판) | 같은 폴더의 다음 화 · 자막 찾기 | 이 Mac의 앱 설정(보안 범위 북마크) | 아니요 |
| Claude API 키(넣은 경우만) | 자막 번역 | 이 Mac의 키체인 | Anthropic에만, 번역할 때 |
| 번역할 자막 글자(번역을 고른 경우만) | 자막을 한국어로 번역 | 번역 결과(.ko.srt)는 설정대로 영상 옆 또는 이 Mac의 앱 폴더 | **Anthropic(Claude API)에 보냄** — 아래 참고 |
| 로그(앱 · 재생 · 설정 변경 · 멈춤 기록) | 문제를 찾을 때 | 이 Mac의 앱 로그 폴더 | 아니요(사용자가 「로그 내보내기…」로 직접 저장한 zip만, 사용자가 고른 곳에) |

## 자막 번역(Claude)

- 사용자가 자기 Claude API 키를 넣고 번역을 고를 때만, 고른 자막의 **글자**를 Anthropic의 Claude API(`api.anthropic.com`)로 보냅니다. 영상 · 소리 · 파일 이름 · 폴더 경로는 보내지 않습니다.
- App Store판은 처음 번역할 때 Anthropic으로 보낼지 묻고, 허락한 뒤에만 보냅니다. 설정 › 일반 › 저장된 값 초기화(기록)로 허락을 거둘 수 있습니다.
- 보낸 글자는 사용자의 Anthropic 계정으로 처리되며 Anthropic의 약관과 개인정보 처리방침(https://www.anthropic.com/legal/privacy)을 따릅니다. 개발자는 그 글자를 받거나 볼 수 없습니다.
- 「연결 확인」은 키가 맞는지 확인하려고 Anthropic에 모델 목록을 묻습니다(자막은 보내지 않음).

## 지우기

- 설정 › 일반 › 저장된 값 초기화로 화면 · 재생 설정 · 기록을 지울 수 있습니다. 설정 › 로그 › 「로그 초기화…」로 로그를 지웁니다. 설정 › 일반 › 허용한 폴더 › 「모두 잊기…」로 허용한 폴더를 지웁니다.
- 앱을 지우면 앱 설정 · 로그 · 번역 결과도 함께 지울 수 있습니다.
- 직접 내려받는 판(GitHub)은 새 버전을 확인할 때만 이 저장소의 `appcast.xml`을 읽습니다(GitHub 서버에 일반 웹 요청, 개인정보를 붙여 보내지 않음). App Store판은 업데이트를 App Store가 합니다.

문의: https://github.com/d2ntr5/chitra-releases/issues

---

# Chitra Privacy Policy

Effective: 2026-12-06

Chitra (a video player for Mac) **collects no personal data.** Nothing is sent to the developer, and there are no analytics, ads, crash reporting or remote configuration.

- Videos and subtitle files you open are only read. Your list, resume positions, watched episodes, per-series audio/subtitle languages, opening ranges, allowed folders (App Store version, security-scoped bookmarks) and logs stay on your Mac.
- **Subtitle translation (Claude):** only when you enter your own Claude API key and choose to translate, the **text** of the chosen subtitle is sent to Anthropic's Claude API (`api.anthropic.com`). Video, audio, file names and folder paths are not sent. The App Store version asks before sending for the first time and sends only after you allow it; you can withdraw this in Settings › General › Reset saved values (history). The text is processed under your Anthropic account and Anthropic's terms and privacy policy (https://www.anthropic.com/legal/privacy); the developer never receives it. “Check connection” asks Anthropic for the model list to verify the key (no subtitles are sent).
- Your API key is stored in this Mac's keychain.
- You can delete settings, history, logs and allowed folders in Settings at any time, or remove them together with the app.

Contact: https://github.com/d2ntr5/chitra-releases/issues
