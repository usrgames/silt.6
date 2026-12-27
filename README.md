# silt

The releases of silt, a pour of sand split by three pegs to fill every bin to its line, for the terminal from [usr.games](https://usr.games). Its page is [usr.games/silt](https://usr.games/silt), where it also plays in the browser.

This repository holds what a player downloads, and none of the game's source.

## Install

With [tty1](https://usr.games/tty1), the usr.games launcher:

```
tty1 install silt
```

Or by hand, from the [latest release](https://github.com/usrgames/silt.6/releases/latest): take the archive for your system, `silt_OS_ARCH.tar.gz` (`darwin` or `linux`, `arm64` or `amd64`, or `windows`, `amd64` only), with `manifest.json` and `manifest.json.sig`. Check them as [KEYS.md](https://github.com/usrgames/usr.games/blob/main/KEYS.md#check-a-release-by-hand) says, then unpack the archive and run `./silt`.

It needs a terminal of 80 columns by 24 rows or more.

## How to play

The manual page holds the rules and the keys: `tty1 man silt`. It comes in the archive too, as `silt.6`.

## Report a fault

[Open an issue](https://github.com/usrgames/silt.6/issues/new) here. Say what you did, what happened, which terminal you use, and what `silt -version` prints.

## License

You may download silt, install it and play it, free of charge; [LICENSE](LICENSE) is the whole of what it allows. [NOTICES](NOTICES) holds the licences of Go and of the modules the game is built from.
