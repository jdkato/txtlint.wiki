Welcome to the Vale wiki! Let's get started 💥! The installation process consists of two part:

1. A directory where you'll store your [individual styles](https://github.com/jdkato/vale/wiki/Styles).
2. The actual Vale executable, which you can [download here](https://github.com/jdkato/vale/releases).

You can put these anywhere you want. If you're not sure how to get started, check out one of our guides below.

- [Getting Started with Vale (Windows)]() (Coming soon.)
- [Getting Started with Vale (macOS)](https://jdkato.github.io/2017/02/26/getting-started-with-vale-mac.html)
- [Getting Started with Vale (Ubuntu)]() (Coming soon.)

## Verifying Downloads

Releases are signed with my [public key](https://jdkato.github.io/jdkato_gpg_key.asc). To verify a release, you can do the following:

```bash
# after downloading my public key, we need to import it
$ gpg --import jdkato_gpg_key.asc
# verify the signature (replace "macOS-64bit.tar.gz" with your download if necessary)
$ gpg --verify macOS-64bit.tar.gz.asc macOS-64bit.tar.gz
```

## Chocolatey (Windows)

(Coming soon.)

## Go

If you have Go installed, you can simply use:

```bash
$ go get github.com/jdkato/vale
```
