# phosh-overlay-gestures-simple
Additional swipe gestures to use with Phosh using [lisgd](https://git.sr.ht/~mil/lisgd) and [eww](https://github.com/elkowar/eww) (also used as a little hack to partially block input on the right edge with blank transparent narrow widget, so the swipes would not be passed to the underlying application)).

Made for use with [Droidian port for Poco X3 Pro](https://github.com/droidian-vayu/device-page), although I think it should work anywhere with Phosh (or maybe even without, nothing Phosh-specific here, maybe only keybinding emulation).

Simplified fork of [phosh-overlay-gestures](https://github.com/vacuumbeef/phosh-overlay-gestures) by vacuumbeef, the upstream app is available in it's apt repo.

Installable .deb is built by github actions.

## Dependencies
- [lisgd](https://git.sr.ht/~mil/lisgd)
- [eww](https://github.com/elkowar/eww)
- [wtype](https://github.com/atx/wtype)

## Usage

* LISGD_INPUT_DEVICE variable should be exported pointing your touchscreen device, can be found with `libinput debug-events`. For example:

`export LISGD_INPUT_DEVICE="/dev/input/event4"`

* `phosh-overlay-launch.sh` launches the whole thing.

An example .desktop file is included in the files, it can be placed in $HOME/.config/autostart to start the app automatically at login.
  
### Gestures

<b>Right edge:</b>

* Right-to-Left short swipe - Emulate Escape

* Right-to-Left long swipe - Emulate Ctrl+q

* Short vertical swipe up - Toggle clipryx password manager (or change for launching other apps)

* Short vertical swipe down - Toggle the notification drawer

<b>Bottom edge:</b>

* Horizontal swipes - Switch windows back and forth

<b>Bottom left corner:</b>

* Down-Left-to-Up-Right short swipe -  Switch keyboard layout

<b>Bottom right corner:</b>

* Down-Right-to-Up-Left swipe - Emulate Alt+F4
