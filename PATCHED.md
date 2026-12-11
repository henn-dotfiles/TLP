# henn-dotfiles/TLP

TLP from upstream `main`, packaged with upstream's own Debian packaging so
TLP, TLP-RDW and TLP-PD install as real debs on Ubuntu.

Ubuntu ships TLP 1.8.0, which has no `tlp-pd`. The desktop shell needs
`tlp-pd` for the power profile D-Bus interface.

## Branches

- `henn/deb`: adds `debian/` from upstream's `debian/current` branch, with a
  local `-0henn<N>` version above Ubuntu's.
- `henn/platform-profile-class`: when `/sys/firmware/acpi/platform_profile`
  refuses a profile (it rejects `custom`), write it through
  `/sys/class/platform-profile/*/profile`. Needed for
  `PLATFORM_PROFILE_ON_PRF=custom` on Lenovo Legion/LOQ.
- `henn/pd-no-performance-on-battery`: tlp-pd follows UPower's `OnBattery`
  and offers no performance profile on battery: it is left out of
  `Profiles`, refused by `Set(ActiveProfile)`, turned into balanced for
  holds, and left for balanced if still active after unplugging.
- `henn/bluetooth-power-source`: when the power source changes, and at
  startup, turn Bluetooth on for AC and off for battery. It stays on if a
  device is connected. Follows the power source, not the TLP profile.

## Build

    dpkg-buildpackage -us -uc -b
    sudo apt-get install -o Dpkg::Options::=--force-confold ../tlp_*.deb ../tlp-rdw_*.deb ../tlp-pd_*.deb

Pin Ubuntu's packages out so apt never replaces these:
`/etc/apt/preferences.d/henn-tlp` with `Pin: release o=Ubuntu`,
`Pin-Priority: -1` for tlp, tlp-rdw, tlp-pd and power-profiles-daemon.
