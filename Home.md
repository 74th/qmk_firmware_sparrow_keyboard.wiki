# Sparrow Keyboards

See qmk_firmware documentation for more information

## add git repository

If you have already checked out the github.com/qmk/qmk_firmware repository, add this repository as a remote sparrow

```
git remote add sparrow https://github.com/74th/qmk_firmware_sparrow_keyboard/
git switch sparrow
```

## Sparrow62 rev2

```
qmk compile -kb sparrow62/rev2 -km default
```

## Sparrow60C

```
qmk compile -kb sparrow60c -km default
```

## SparrowDial

```
qmk compile -kb sparrowdial -km default
```