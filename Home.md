# Sparrow Keyboards

See qmk_firmware documentation for more information

## add git repository

If you have already checked out the github.com/qmk/qmk_firmware repository, add this repository as a remote sparrow

```
git remote add sparrow https://github.com/74th/qmk_firmware_sparrow_keyboard
git switch sparrow
```

## Sparrow62 rev2

https://github.com/74th/qmk_firmware_sparrow_keyboard/tree/sparrow/keyboards/sparrow62/rev2

```
qmk compile -kb sparrow62/rev2 -km default
```

## Sparrow60C

https://github.com/74th/qmk_firmware_sparrow_keyboard/tree/sparrow/keyboards/sparrow60c

```
qmk compile -kb sparrow60c -km default
```

## SparrowDial

https://github.com/74th/qmk_firmware_sparrow_keyboard/tree/sparrow/keyboards/sparrowdial

```
qmk compile -kb sparrowdial -km default
```

## SparrowS v3 (Sparrow62 rev3)

https://github.com/74th/qmk_firmware_sparrow_keyboard/tree/sparrow/keyboards/sparrow62/rev3

To use the additional 4-keys pad, rewrite config.h as follows.

```
// 右手左側の追加4キーオプション使用時は1にする
#define USE_RIGHT_4KEYS 1
```

```
qmk compile -kb sparrow62/rev3 -km default
```

