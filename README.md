# Android 12L on the BlackBerry Q10 (Naples)

Naples runs Android 12L (LineageOS 19.1, unofficial) on the original hardware of the BlackBerry Q10. BlackBerry 10 stays
installed, and a restart brings it back.

**This page is only a signpost.** The source code, downloads, guides and issues are in
**[boartat/bb2droid](https://github.com/boartat/bb2droid)**.

- [Download Naples 0.2.0](https://github.com/boartat/bb2droid/releases/tag/v0.2.0-naples)
- [Installation guide](https://github.com/boartat/bb2droid/blob/naples-q10/docs/naples-install.md)
- [Current status and risks](https://github.com/boartat/bb2droid#status)
- [Questions and problems](https://github.com/boartat/bb2droid/issues)

| | |
|---|---|
| Supported | BlackBerry Q10, model **SQN100-3**, BB10 10.3.3.3216. Tried on one phone |
| Working | Display, GPU, touch, keyboard, Wi-Fi, Bluetooth, sound, both cameras, internal storage |
| Not tested | Calls, SMS, mobile data, GPS, NFC, headset |
| Missing | VoLTE, deep sleep |

**Before you start:** the phone must be rooted, and rooting erases it. This is experimental and you can lose the phone. Do not
rely on it for emergency calls.

## 한국어

블랙베리 Q10을 개조없이 안드로이드 12L을 설치하는 비공식 포팅입니다. BB10은 지워지지않으며, 다시 시작하면 BB10으로
돌아갑니다. **이곳은 안내 페이지입니다.** 소스와 설치파일, 문의는 [boartat/bb2droid](https://github.com/boartat/bb2droid)에
있습니다. 감사합니다.

- [내려받기](https://github.com/boartat/bb2droid/releases/tag/v0.2.0-naples)
- [설치 설명서](https://github.com/boartat/bb2droid/blob/naples-q10/docs/naples-install.ko.md)
- [루팅 설명서](https://github.com/boartat/bb2droid/blob/naples-q10/docs/naples-root.ko.md) (루팅하면 폰의 내용이 모두 지워집니다)

긴급전화가 작동하는지 확인을 못해봤으니 의존하지마세요.

## Credits

Naples is a port of [meowingwhitey/bb2droid](https://github.com/meowingwhitey/bb2droid), made for the BlackBerry Classic. The
handoff from BB10 to Linux comes from that project. Everyone else is named in the
[full credits](https://github.com/boartat/bb2droid#credits--acknowledgements). The code and documentation were written with a
large language model (LLM).

Unofficial and without warranty. Not affiliated with BlackBerry Limited, the LineageOS project, Google LLC or the original
bb2droid project. The names belong to their owners.
