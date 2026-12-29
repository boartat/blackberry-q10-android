# Android 12L on the BlackBerry Q10 (Naples)

<p align="center"><img src="docs/images/naples-banner.png" width="720" alt="Naples: a bb2droid fork for BlackBerry Q10"></p>

Naples runs Android 12L (LineageOS 19.1, unofficial) on the original hardware of the BlackBerry Q10. BlackBerry 10 stays
installed, and a restart brings it back.

**As far as I know, this is the first public release, with source code and install files, of Android running on the original
hardware of the Q10** (as of 29 December 2026).

**This page is only a signpost.** The source code, downloads, guides and issues are in
**[boartat/bb2droid](https://github.com/boartat/bb2droid)**.

- [Download Naples 0.2.1](https://github.com/boartat/bb2droid/releases/tag/v0.2.1-naples)
- [Installation guide](https://github.com/boartat/bb2droid/blob/naples-q10/docs/naples-install.md)
- [Current status and risks](https://github.com/boartat/bb2droid#status)
- [Questions and problems](https://github.com/boartat/bb2droid/issues)

| | |
|---|---|
| Supported | BlackBerry Q10, model **SQN100-3**, BB10 10.3.3.3216. Tried on one phone |
| Working | Display, GPU, touch, keyboard, Wi-Fi, Bluetooth, sound, both cameras, NFC (reading a card), headset, internal storage |
| Works | GPS: the first position took 9 minutes at a window |
| Not tested | Calls, SMS, mobile data |
| Missing | VoLTE, deep sleep |

**Before you start:** the phone must be rooted, and rooting erases it. This is experimental and you can lose the phone. Do not
rely on it for emergency calls.

## Pictures

<table>
<tr>
<td><img src="docs/images/naples-switching.jpg" width="150" alt="BlackBerry Q10: Boot Chooser under BB10"></td>
<td><img src="docs/images/naples-boot.jpg" width="150" alt="BlackBerry Q10: Start picture"></td>
<td><img src="docs/images/naples-home.jpg" width="150" alt="BlackBerry Q10: Home screen"></td>
<td><img src="docs/images/naples-quick-settings.jpg" width="150" alt="BlackBerry Q10: Quick settings"></td>
<td><img src="docs/images/naples-camera.jpg" width="150" alt="BlackBerry Q10: Camera"></td>
</tr>
<tr>
<td align="center">Boot Chooser under BB10<br>BB10에서 전환</td>
<td align="center">Start picture<br>시작 화면</td>
<td align="center">Home screen<br>홈 화면</td>
<td align="center">Quick settings<br>빠른 설정</td>
<td align="center">Camera<br>카메라</td>
</tr>
</table>

<p align="center"><img src="docs/images/naples-start.gif" width="250" alt="From BB10 to the Android home screen"><br>BB10 → Android (실제 약 1분 47초, 대기 시간 제외)<br>About 1 min 47 s in real time, waiting not included</p>

## New in 0.2.1

<table>
<tr>
<td align="center"><img src="docs/images/naples-021-recent-apps.gif" width="230" alt="Naples 0.2.1: Recent apps"><br>Recent apps<br>최근 앱 넘기기</td>
<td align="center"><img src="docs/images/naples-021-quick-settings.gif" width="230" alt="Naples 0.2.1: Quick settings"><br>Quick settings<br>빠른 설정 접기</td>
<td align="center"><img src="docs/images/naples-021-power-menu.gif" width="230" alt="Naples 0.2.1: Power menu"><br>Power menu<br>화면에 맞춘 전원 메뉴</td>
</tr>
</table>

Recorded on the phone itself. [Everything that is new](https://github.com/boartat/bb2droid/releases/tag/v0.2.1-naples)

## 한국어

블랙베리 Q10을 개조없이 안드로이드 12L을 설치하는 비공식 포팅입니다. BB10은 지워지지않으며, 다시 시작하면 BB10으로
돌아갑니다. **이곳은 안내 페이지입니다.** 소스와 설치파일, 문의는 [boartat/bb2droid](https://github.com/boartat/bb2droid)에
있습니다. 감사합니다.

**제가 아는 한, Q10의 원래 하드웨어에서 안드로이드를 켜고 소스와 설치 파일까지 공개한 첫 사례입니다.** (2026년 12월 29일 기준)

- [내려받기](https://github.com/boartat/bb2droid/releases/tag/v0.2.1-naples)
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
