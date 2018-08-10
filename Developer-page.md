# Run test

```
$ make run
```

# Relase Process

## Build & Make tar & zip all distribution

```
$ make dist
$ make cross-build
```

## Version code update

```
$ sed -i -e 's/VERSION  := vX.X.X/VERSION  := vY.Y.Y/g' README.md
$ make readme-upde
```

## Release with tag

```
$ make release
```