# Packages for the two-margins fork

## Arch Linux and CachyOS (x86_64)

Install `base-devel` and `git`, then run these commands as your regular user.

```sh
git clone --branch two-margins https://github.com/advaypakhale/xournalpp.git
cd xournalpp/packaging/arch
makepkg --syncdeps --install
```

The recipe builds the checked-out Git commit. It installs the usual
`xournalpp` command and desktop entry. Pacman will ask to remove the
distribution's `xournalpp` package if installed. To upgrade, pull the branch
and run `makepkg --syncdeps --install` again.

The [Build Arch package workflow](../.github/workflows/build-arch.yml) also
uploads a package you can install with `sudo pacman -U /path/to/package.pkg.tar.zst`.
Build locally if the artifact's libraries differ from the ones on your machine.

## Ubuntu and Debian

Run [Build deb](../.github/workflows/build-deb.yml) on `two-margins`. Select
the distribution and architecture you plan to install on. Download and
extract the workflow artifact, then install the `.deb` with
`sudo apt install ./xournalpp-*.deb`.

The Debian package uses the name `xournalpp`. It replaces the distribution
package and can itself be replaced by a newer distribution package.
