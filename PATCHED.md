# henn-dotfiles/TLP

TLP from upstream `main`, packaged with upstream's own Debian packaging so
TLP, TLP-RDW and TLP-PD install as real debs on Ubuntu.

Ubuntu ships TLP 1.8.0, which has no `tlp-pd`. The desktop shell needs
`tlp-pd` for the power profile D-Bus interface.

## Branches

- `henn/deb`: adds `debian/` from upstream's `debian/current` branch, with a
  local `-0henn1` version above Ubuntu's.

## Build

    dpkg-buildpackage -us -uc -b
    sudo apt-get install -o Dpkg::Options::=--force-confold ../tlp_*.deb ../tlp-rdw_*.deb ../tlp-pd_*.deb

Pin Ubuntu's packages out so apt never replaces these:
`/etc/apt/preferences.d/henn-tlp` with `Pin: release o=Ubuntu`,
`Pin-Priority: -1` for tlp, tlp-rdw, tlp-pd and power-profiles-daemon.
