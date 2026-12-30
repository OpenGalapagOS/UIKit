# UIKit

**GalapagOS에서 도는 iOS 앱의 화면입니다.**

[English](../../README.md) · **한국어**

> UIKit은 독립 구현인 GalapagOS의 한 부분입니다. Apple Inc.와 제휴하거나 Apple의 승인이나 후원을
> 받지 않았습니다. [상표](#상표)를 보십시오.

## 무엇인가

UIKit은 iOS 앱을 이루는 것입니다. 앱의 시작, 화면, 버튼과 목록, 터치와 제스처입니다. 이것이 있으면 iOS
앱을 휴대전화 모양의 그림 없이 컴퓨터의 창 하나로 돌릴 수 있습니다.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS)는 부분들을 합치고 저마다의 판을 고정하는
레포입니다.

## 상태

아직 쓴 것이 없습니다. 같은 그리기 위에 서므로, 첫 macOS 앱이 창을 띄운 다음에 씁니다.

## 담는 것

| 부분 | 하는 일 |
|---|---|
| UIKit | 뷰, 뷰 컨트롤러, 컨트롤, 글자, 터치입니다 |
| iOS 앱의 시작 | 앱의 첫 호출부터 첫 화면까지, 그리고 뒤로 갔다가 돌아오는 일입니다 |
| 제스처 | 터치나 그 자리를 대신하는 마우스가 무엇을 뜻하는지입니다 |

## 시작하는 곳

| 부분 | 소스 |
|---|---|
| 모두 | 여기서 새로 씁니다. 다만 [WinObjC](https://github.com/microsoft/WinObjC)(MIT)를 먼저 검토합니다. 같은 Objective-C이지만 2022년에 멈췄습니다. 거기에서 시작할지는 정하지 않았습니다 |

## 경계

- **CoreGraphics, CoreText, QuartzCore로 그립니다.** 셋은 AppKit 레포에 있습니다. AppKit 자체는 쓰지 않습니다.
- **창은 창 서버에서 얻습니다.** WindowServer 레포의 라이브러리를 거칩니다.
- **ARM용 코드를 다른 프로세서에서 돌리는 일**은 이 레포의 일이 아닙니다.
- **iOS와 iPadOS의 홈 화면**은 Desktop에 있습니다.

## 기여

일은 `develop` 브랜치에서 하고, `main` 은 PR로 받습니다. PR은 `develop` 에 열어 주십시오. commit 하나에
변경 하나를 담고, 동작이 바뀌면 시험을 함께 넣습니다.

## 라이선스

여기서 쓴 것은 [Apache-2.0](../../LICENSE)입니다.

## 상표

Apple, iPadOS, macOS는 미국과 그 밖의 나라에 등록된 Apple Inc.의 상표입니다. iOS는 미국과 그 밖의 나라에서 Cisco의 상표이거나 등록 상표입니다.
여기서는 UIKit이 무엇과 호환되는지 말하는 데만 씁니다.
