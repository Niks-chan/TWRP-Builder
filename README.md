
<h1 align="center">
  <br>
  <a href="https://github.com/Niks-chan/TWRP-Builder"><img src="https://raw.githubusercontent.com/Niks-chan/TWRP-Builder/TeamWin/TWRP-Builder.png" alt="Welcome to TeamWin Recovery Project 👋" width="600"></a>
  <br>
 TeamWin Recovery Project Builder ✨
  <br>
</h1>

<h4 align="center">TWRP is the leading custom recovery used to install custom software on your device!</h4>


<p align="center">
<a>
  <img alt="Version" src="https://img.shields.io/badge/version-3.7.1-blue.svg?cacheSeconds=2592000" />
  </a>

<a>
  <img alt="Status" src="https://img.shields.io/badge/status-stable-deepgreen.svg" />
  </a>

  <a href="https://t.me/dev_niks" target="_blank">
    <img alt="chat" src="https://img.shields.io/badge/chat-on--telegram-lightblue.svg" />
  </a>

  <a href="https://t.me/niks_chan">
      <img src="https://img.shields.io/badge/SayThanks.io-%E2%98%BC-1EAEDB.svg">
  </a>
  <a href="https://www.gnu.org/licenses/gpl-3.0.html" target="_blank">
    <img alt="License: GPL v3" src="https://img.shields.io/badge/License-GPLv3-blue.svg" />
  </a>
</p>

<p align="center">
  <a href="#key-features">Key Features</a> •
  <a href="#how-to-build">How To build</a> •
  <a href="#download">Download</a> •
  <a href="#follow-me">Follow Me</a> •
  <a href="#credits">Credits</a> •
  <a href="#support">Support</a> •
  <a href="#license">License</a>
</p>

<h3 align="center">
  🏠 <a href="https://github.com/Niks-chan/TWRP-Builder">Homepage</a> •
  📥 <a href="https://t.me/dev_niks">Unofficial Devices</a>
</h3>

## Key Features

* Backups of partitions in TAR or raw Image format
* Restore backups from internal storage, external SD storage or OTG devices
* Custom Firmware installation
* Partition wiping
* File deletion
* Terminal access
* ADB Root Shell
* Theme Support
* Possible decryption support depending on device

-----

## How To Build

⚙️ Build

```bash
$ Just go to the github actions tab and set up your parameters
````

## Parameter Description
| Name | Description | Example |
| ------------ | -------------------- | ------------ |
| `MANIFEST_BRANCH` | Source branch | android-14.0 |
| `DEVICE_TREE` | Device tree address | https://github.com/Niks-chan/android_device_samsung_a51-twrp |
| `DEVICE_TREE_BRANCH` | Device branch that you want to use for build (typically corresponds to the manifest branch) | twrp-14 |
| `DEVICE_PATH` | path for your device model codename | device/samsung/a51 |
| `DEVICE_NAME` | your device model codename | a51 |
| `MAKEFILE_NAME` | Device tree makefile name | twrp_a51 |
| `BUILD_TARGET` | Build Target Partition (boot/recovery/vendor_boot) | recovery |
| `LDCHECK_PATH` | path to your target binary file, ie. | recovery/root/system/bin/qseecomd |
|  | Note: If you are building manually/locally and you want to use ldcheck for checking dependencies, visit [this](https://github.com/TeamWin/android_device_qcom_twrp-common/tree/android-11#using-ldcheck-to-find-dependencies) for guide. |  |

-----

## Download

You can download the latest version of my Unofficial TWRP build via [telegram channel](https://t.me/dev_niks) or [github repository](https://github.com/Niks-chan).

## Follow Me

* GitHub: [@Niks-chan](https://github.com/Niks-chan/)
* Telegram: [@niks_chan](https://t.me/niks_chan)


## Credits

This software uses the following open source project(s):

* [TWRP](https://github.com/minimal-manifest-twrp)


## Support

Give a ⭐️ if this project helped you!

## License

Copyright © 2014 - 2024 [TeamWin Recovery Project](https://github.com/TeamWin/).<br />
This project is licensed under the [GNU General Public License v3](https://www.gnu.org/licenses/gpl-3.0.html).

***
> [TeamWin Recovery Project Team]()