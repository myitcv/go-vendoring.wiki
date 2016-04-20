[`master`](https://github.com/myitcv/go-vendoring/tree/master) - the original branch behind https://github.com/golang/go/issues/15201

### Features key
1. _"Symlink"-based_ - the subject of this proposal
2. _Unix symlink-based_ 
3. _Full symlink from `_vendor` to self_
4. _Partial symlink from `_vendor` to self_ - (no circular reference from `cmd`)
5. _Public packages_
6. _Public binaries_
7. _Binary-internal packages_


### Branch-feature matrix

|#|Feature|`branch-1`|
|:----:|------|:--------:|
|1|"Symlink"-based|:no_entry:|
|2|Unix symlink-based|:ok:|
|3|Full symlink from `_vendor` to self |:no_entry:|
|4|Partial symlink from `_vendor` to self |:ok:|
|5|Public packages|:ok:|
|6|Public binaries|:ok:|
|7|Binary-internal packages|:ok:|
