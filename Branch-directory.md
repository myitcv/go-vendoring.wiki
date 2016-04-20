[`master`](https://github.com/myitcv/go-vendoring/tree/master) - the original branch behind https://github.com/golang/go/issues/15201

### Features key
1. **"Symlink"-based** - the subject of this proposal
2. **Unix symlink-based** 
3. **Full symlink from `_vendor` to self**
4. **Partial symlink from `_vendor` to self** - (no circular reference from `cmd`)
5. **Public packages**
6. **Public binaries**
7. **Binary-internal packages**

### Branch-feature matrix

|Feature|Branch|`branch-1`|
|------|------|:--------:|
|1.|"Symlink"-based|⛔|
|2.|Unix symlink-based|🆗|
|3.|Full symlink from `_vendor` to self |🆗|
|4.|Partial symlink from `_vendor` to self |🆗|
|5.|Public packages|🆗|
|6.|Public binaries|🆗|
|7.|Binary-internal packages|🆗|
