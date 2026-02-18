# Linux Full History
## What is this?

It's a git tree containing the full history the Linux Kernel.

It was originally created by [Yoann Padioleau](https://lwn.net/Articles/285366/), based on historical trees reconstructed by Dave Jones and Thomas Gleixner, and Linus' mainline tree.

It was then mirrored by [Rob Landley](https://landley.net/kdocs/fullhist/) who also updated it and hosted it when Yoann's site went away.

I then converted it to use replace objects instead of grafts, and recreated some of the tags because the originals were too old for github to recognise them.

## How to use it

### On Github

Github doesn't seem to actually use the grafts in the web interface. So you
can't search for commits prior to the grafts for example.

You can still use tags: https://github.com/mpe/linux-fullhistory/tags/

And see the tree for a tag: https://github.com/mpe/linux-fullhistory/tree/v1.0.0

Or a file at a given tag: https://github.com/mpe/linux-fullhistory/blob/v0.0.1/kernel/fork.c

Or the history for a file starting from a tag: https://github.com/mpe/linux-fullhistory/commits/v1.0.0/kernel/fork.c

## To clone

```
$ git clone https://github.com/mpe/linux-fullhistory.git
$ cd linux-fullhistory
$ git fetch origin 'refs/replace/*:refs/replace/*'
From https://github.com/mpe/linux-fullhistory
 * [new ref] refs/replace/1da177e4c3f41524e886b7f1b8a0c1fc7321cac2 -> refs/replace/1da177e4c3f41524e886b7f1b8a0c1fc7321cac2
 * [new ref] refs/replace/26245c315da55330cb25dbfdd80be62db41dedb2 -> refs/replace/26245c315da55330cb25dbfdd80be62db41dedb2
```

You can now run git log, and other operations, and they will traverse the full
history:

```
$ git log --format=oneline Makefile | tail -5
6d68f3b69bc3c8d17ed2d272f4355d78937fb3e5 [PATCH] Linux-0.95 (March 8, 1992)
9d4ad8b823e99329530f2e0483211ac06c130e2b Linux-0.12 (January 15, 1992)
9df5e9fac79abbd846d6cdc1e5ee674fb2fb184d Linux-0.11 (December 8, 1991)
15739c07d39813f00f7660de5617ce0ca177869d Linux 0.10 (November 11, 1991 ???)
cff5a6fb66765e90470f4d9ca2398da0ca3c75d5 Linux-0.01 (September 17, 1991)
```

Or for a file/directory that no longer exists in `HEAD`:

```
$ git log --format=oneline -- arch/ppc | tail -5
3005edc968e36ef8444ac168a045cc2518e4fc34 Import 1.3.54
7abbfa00a96e5a7fa1e700ec448b605e59ee7d38 Import 1.3.53
d2ba8f583fbbfefb9a8fc2a8271e7b5ab25084cd Import 1.3.50
2c21eae793ce350998d011534bdecbe522ad7c17 Import 1.3.46
238327caacec57ec3c9e6a1db02370f3deec0c93 Import 1.3.45
```

## Some notable commits through history
* [The beginning v0.0.1](https://github.com/mpe/linux-fullhistory/tree/v0.0.1)
* [The first GPL'ed release v0.95](https://github.com/mpe/linux-fullhistory/commit/6d68f3b69bc3c8d17ed2d272f4355d78937fb3e5)
* [The original creation of `arch` (1.1.45)](https://github.com/mpe/linux-fullhistory/commit/48746ef4c75816ef2081123f058c4c064b970c5d)
* [First appearance of `arch/alpha` (1.1.67)](https://github.com/mpe/linux-fullhistory/commit/0b92b19e1c58b7e7f39d9dbc01594567e94c6728)
* [First appearance of `arch/sparc` (1.1.71)](https://github.com/mpe/linux-fullhistory/commit/75cda13b7c3e65805dd01b89363967b3e3cc3de5)
* [First appearance of `arch/ppc` (1.3.45)](https://github.com/mpe/linux-fullhistory/commit/238327caacec57ec3c9e6a1db02370f3deec0c93)
* [First appearance of `arch/arm` (2.1.80)](https://github.com/mpe/linux-fullhistory/commit/3c2a0eb7ba89feae72613951f98baf5a48b156c3)
* [Original `arch/ppc64` port (v2.6.0)](https://github.com/mpe/linux-fullhistory/commit/c3aa9878533e724f639852c3d951e6a169e04081)
* [Introduction of the flattened device tree for pseries & powermac (v2.6.9)](https://github.com/mpe/linux-fullhistory/commit/689fe5072fe9a0dec914bfa4fa60aed1e54563e6)
* [`arch/ppc64` VDSO addition (v2.6.12)](https://github.com/mpe/linux-fullhistory/commit/5f2dd691b62da9d9cc54b938f8b29c22c93cb805)
* [First appearance of `struct pt_regs`](https://github.com/mpe/linux-fullhistory/commit/6d68f3b69bc3c8d17ed2d272f4355d78937fb3e5#diff-b83a12510ae1926e3a4053b274929fede6918ca47fc4b96899753faa60703152R32)

* [First appearance of `get_user_byte/put_user_byte()` in asm/segment.h (v0.99.13)](https://github.com/mpe/linux-fullhistory/commit/7f2bbbe9cd7b0d23de65b969940f53bfb2dcde48), previously called `get_fs_byte()` etc. in [v0.0.1](https://github.com/mpe/linux-fullhistory/commit/cff5a6fb66765e90470f4d9ca2398da0ca3c75d5).
* [First appearance of `access_ok()` & `copy_to/from_user()` in asm-i386/segment.h (v2.1.4)](https://github.com/mpe/linux-fullhistory/commit/54533213f7295beb017c9ea91940a6c09c6c65c6)
* [Introduction of futexes](https://github.com/mpe/linux-fullhistory/commit/2a89cfe8b19a27042e2f186cc43853b8a6eec9e9) (v2.5.6)
