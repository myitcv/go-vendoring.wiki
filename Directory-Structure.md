```sh
.
├── cmd
│   └── a
│       └── vendor -> ../../_vendor/src            # target = /my/go/path/src/github.com/myitcv/go-vendoring/_vendor/src
├── mylib1
├── mylib2
└── _vendor
    ├── pkg
    │   └── linux_amd64
    │       ├── bitbucket.org
    │       │   └── pkg
    │       └── github.com
    │           └── pborman
    └── src
        ├── bitbucket.org
        │   └── pkg
        │       └── inflect
        └── github.com
            ├── myitcv
            │   └── go-vendoring -> ../../../..     # target = /my/go/path/src/github.com/myitcv/go-vendoring
            └── pborman
                └── uuid
```