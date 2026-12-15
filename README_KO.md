<p align="center">
  <img src="assets/logo.svg" width="72" height="72" alt="Simple Chat Hub 로고">
</p>

# Simple Chat Hub

**한 번 질문하고, 여러 AI로 교차 검증.**

[공식 사이트](https://chathub.aipilot.cc/?lang=ko) · [자주 묻는 질문](https://chathub.aipilot.cc/faq?lang=ko) · [피드백](https://chathub.aipilot.cc/feedback?lang=ko) · [변경 내역](https://chathub.aipilot.cc/changelog?lang=ko)

[English](README.md) · [简体中文](README_CN.md) · [繁體中文](README_TW.md) · [Español](README_ES.md) · [Русский](README_RU.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Português](README_PT_BR.md) · [日本語](README_JA.md) · **[한국어](README_KO.md)**

Simple Chat Hub는 ChatGPT, Gemini, Claude, DeepSeek, Doubao, Kimi 등 AI 플랫폼의 웹사이트를 한 창에 나란히 보여 줍니다. 공통 입력창에 질문을 한 번 쓰면 모든 플랫폼이 답합니다. 이어서 답변 종합을 사용해 보세요. AI 하나가 모든 답변을 읽고 어떤 점이 같고 어떤 점이 다른지, 결론은 무엇인지 정리해 줍니다.

각 플랫폼의 웹사이트와 이미 로그인한 계정을 그대로 사용합니다. API 키도, Simple Chat Hub 계정 가입도 필요 없습니다.

![Simple Chat Hub: ChatGPT, Gemini, DeepSeek가 같은 여행 질문에 나란히 답하고, 오른쪽 종합 열에서 ChatGPT가 답변을 종합하는 화면](screenshots/workspace-writing-ko.png)

실제 제품 화면

## 이렇게 활용해 보세요

- **새로운 개념 배우기.** 여러 AI의 설명과 예시를 나란히 읽고, 가장 잘 설명한 곳에서 이어서 질문하세요.
- **자료 조사와 검토.** 같은 자료를 여러 AI에 맡긴 뒤 답변 종합으로 공통된 내용과 더 확인해야 할 부분을 찾으세요.
- **기술 문제 해결.** 여러 가지 접근 방법을 비교하고 하나를 깊이 파고드세요.

## 주요 기능

- **한 번 질문하고 나란히 비교.** 현재 공간의 모든 플랫폼에 같은 질문을 보내면 각 플랫폼 페이지에서 답변이 나란히 표시됩니다. 파일은 선택, 붙여넣기, 끌어 놓기로 첨부할 수 있습니다.
- **답변 종합.** 플랫폼 하나를 골라 모든 답변을 결론, 공통점, 차이점, 주의할 점으로 정리하세요. 익명으로 비교할 수 있고, 종합 결과에서 이어서 질문할 수도 있습니다.
- **각자 이어서 대화.** 플랫폼마다 대화 맥락이 유지되므로 어느 플랫폼에서든 따로 후속 질문을 할 수 있습니다.
- **작업별 공간.** 학습, 리서치, 코딩에 맞는 플랫폼 조합을 저장하고 단축키로 전환하세요. 최대 8열, 열마다 여러 탭, 너비 조절을 지원합니다.
- **프롬프트 라이브러리와 프롬프트 최적화.** 저장해 둔 지시를 클릭 한 번으로 넣고, 생각을 더 명확한 문장으로 다듬으세요.
- **긴 스크린샷.** 한 플랫폼의 전체 대화를 긴 이미지로 저장해 컴퓨터나 모바일에서 읽으세요.
- **저장된 대화.** 각 플랫폼의 현재 대화 링크, 배치, 최근 답변 종합을 저장하고 클릭 한 번으로 다시 여세요.
- **실행 링크.** Alfred, Raycast 같은 런처에서 질문과 함께 Hub를 열고, 자동으로 보내거나 입력만 해 둘 수 있습니다.
- **더 다양한 기능.** 전 세계 AI 플랫폼 30개 이상을 기본 지원하며 사용자 지정 사이트도 추가할 수 있습니다. 단축키 설정, 라이트·다크 테마, 10개 인터페이스 언어를 지원합니다.

## 데스크톱 앱

확장 프로그램과 기능은 같고, 여기에 더해:

- **전역 단축키:** 어떤 앱에서든 ⌥⇧Space(Windows·Linux는 Alt+Shift+Space)로 열고 숨길 수 있습니다.
- **독립된 창:** 브라우저 탭이 필요 없습니다. 창을 닫으면 메뉴 막대나 트레이에서 대기합니다.
- **페이지 로딩과 로그인** 데스크톱 앱은 각 사이트를 직접 열기 때문에 페이지 로딩과 로그인이 대체로 더 안정적입니다.

[데스크톱 앱 다운로드 (Windows / macOS / Linux)](https://chathub.aipilot.cc/?lang=ko#download)

## 설치

**데스크톱 앱** · Windows / macOS / Linux

[앱 다운로드](https://chathub.aipilot.cc/?lang=ko#download) · [GitHub Releases](https://github.com/jackyr/simple-chat-hub-extension/releases)

현재 macOS 및 Windows 설치 파일은 개발자 인증서로 서명되어 있지 않으며, macOS 버전은 Apple의 공증도 받지 않았습니다. 처음 설치하거나 실행할 때 시스템에서 개발자 또는 게시자를 확인할 수 없다는 메시지가 표시될 수 있습니다. 설치 파일은 공식 다운로드 페이지 또는 이 프로젝트의 GitHub Releases에서 받으세요. macOS에서는 DMG를 열고 앱을 응용 프로그램 폴더로 옮기세요. 처음 실행할 때 차단되면 다운로드 출처를 신뢰할 수 있는지 확인한 후 시스템 설정 → 개인정보 보호 및 보안에서 보안 항목으로 스크롤하여 ‘확인 없이 열기’를 선택하세요. 다시 열기를 확인하고 요청되면 인증하세요.

브라우저의 공식 확장 프로그램 스토어에서 설치하세요.

- [Chrome Web Store](https://chromewebstore.google.com/detail/dpfkgaedamhcmkkgeiajeggihmfjhhlj)
- [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/simple-chat-hub/plaobjkecadfmaglmhdaolohmckjgnom)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/simple-chat-hub/)

오프라인으로 설치하려면 [저장소 파일 목록](https://github.com/jackyr/simple-chat-hub-extension)에서 패키지를 다운로드하세요. Chrome / Edge는 `.crx.zip`, Firefox는 `.xpi.zip`을 사용합니다. 압축을 푼 뒤 설치하세요. 수동 설치는 브라우저와 운영체제의 제한을 받으므로 공식 스토어 이용을 권장합니다.

## 시작하기

1. 설치 후 브라우저 툴바의 Simple Chat Hub 아이콘을 클릭하세요(툴바에 고정해 두면 편리합니다).
2. 각 열에서 필요한 플랫폼에 로그인하세요. 열 안에서 로그인되지 않는다면 탭의 안내 아이콘을 눌러 새 탭에서 로그인한 뒤 돌아오세요.
3. 공통 입력창에서 질문하고 답변을 나란히 읽으세요. 결론이 필요할 때 사이드바에서 답변 종합을 여세요.

확장 프로그램은 무료입니다. 계정, 구독, 사용 한도, 네트워크 요건은 각 플랫폼에서 정합니다. 자동 입력과 전송은 각 플랫폼의 웹페이지 구조에 따라 달라지므로, 플랫폼 개편 후에는 설정 업데이트로 대응하기 전까지 잠시 직접 전송해야 할 수 있습니다. 첨부 파일 전송 여부도 플랫폼에 따라 다릅니다. 종합은 내가 선택한 플랫폼이 작성하므로 중요한 결론은 한 번 더 확인하세요.

## Alfred 같은 외부 도구에서 Hub 열기

1. 사이드바에서 원하는 공간에 마우스를 올리고 메뉴에서 **실행 링크 복사**를 선택하세요.
2. 복사한 링크를 실행 도구의 URL 열기 작업에 붙여 넣으세요. 링크에는 현재 설치 환경의 Hub 주소와 선택한 플랫폼이 이미 포함되어 있습니다.
3. 실행 도구가 `{query}`를 한 번만 URL 인코딩한 질문으로 바꾸고, 확장 프로그램이 설치된 브라우저와 프로필에서 **새 탭**을 열도록 설정하세요.
4. 복사한 링크에는 `send=1`이 포함되어 플랫폼이 준비되면 자동으로 전송합니다. `send=1`을 삭제하면 전송하지 않고 공통 입력창에 질문만 채웁니다.

브라우저, 프로필, 설치 방식에 따라 확장 프로그램 주소가 달라지므로 직접 복사한 링크를 사용하세요. 자세한 내용은 [공식 사이트의 자주 묻는 질문](https://chathub.aipilot.cc/faq?lang=ko#launch-link)에서 확인할 수 있습니다.

## 지원 플랫폼

ChatGPT, Gemini, Claude, DeepSeek, Copilot, Grok, Perplexity, Qwen, Kimi, Doubao, Yuanbao, Mistral, Meta, Z.ai 등을 기본으로 제공합니다. 설정에서 사용자 지정 사이트를 추가할 수도 있습니다.

현재 확장 프로그램은 모든 기본 플랫폼을 지원합니다. 브라우저의 개인정보 보호 설정이나 사이트의 로그인 정책 변경으로 페이지 로딩이나 로그인에 문제가 생길 수 있습니다.

[지원 플랫폼 목록 및 알려진 문제 보기](https://chathub.aipilot.cc/platforms?lang=ko)

## 데이터 및 개인정보 안내

스페이스, 프롬프트 라이브러리, 저장된 대화 링크 등 개인 데이터는 모두 로컬에 저장됩니다. 질문과 첨부 파일은 선택한 AI 플랫폼으로 전송됩니다.

답변 종합은 각 플랫폼의 답변을 로컬에서 읽어 내가 선택한 종합 플랫폼에 직접 보내며, Simple Chat Hub 서버를 거치지 않습니다.

제품 개선을 위해 Google Analytics를 통해 버튼 클릭, 키보드 단축키 등 기본적인 인터페이스 사용 통계와 오류 통계를 익명으로 수집합니다.

프롬프트 최적화를 사용하면 입력한 텍스트가 처리를 위해 Simple Chat Hub 서버로 전송됩니다. 이 텍스트를 수집하거나 저장하지 않습니다.

[종합할 답변은 어디로 전송되나요?](https://chathub.aipilot.cc/faq?lang=ko#summary) · [SCH는 어떤 데이터를 수집하나요?](https://chathub.aipilot.cc/faq?lang=ko#privacy)

## 피드백

문제 신고나 개선 제안은 [피드백 페이지](https://chathub.aipilot.cc/feedback?lang=ko) 또는 [GitHub Issues](https://github.com/jackyr/simple-chat-hub-extension/issues)로 보내 주세요. 오류를 신고할 때는 플랫폼, 브라우저, 확장 프로그램 버전, 재현 단계를 함께 알려 주세요.

## 후원

개발과 유지 관리에는 시간과 노력이 필요합니다. 확장 프로그램이 마음에 들거나 도움이 되었다면 커피 한 잔으로 응원해 주세요!

| [Buy Me A Coffee](https://buymeacoffee.com/jackyrao)                                                                          | [PayPal](https://paypal.me/jackyrao)                                                                             | WeChat                                                  |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| <a href="https://buymeacoffee.com/jackyrao" target="_blank"><img src="qrcodes/bmc.png" width="200" alt="Buy Me A Coffee"></a> | <a href="https://paypal.me/jackyrao" target="_blank"><img src="qrcodes/paypal.png" width="200" alt="PayPal"></a> | <img src="qrcodes/wechat.png" width="200" alt="WeChat"> |

## 후원자

프로젝트를 후원해 주시는 모든 분께 감사드립니다. 여러분의 지원이 꾸준한 개발에 도움이 됩니다.

[후원자 목록 보기](DONORS.md)
