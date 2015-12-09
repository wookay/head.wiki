rm -rf golang/go-darwin-amd64-bootstrap 
export GOROOT_BOOTSTRAP="$(CURDIR)/golang/go1.4" && cd golang/go/src && GOOS=darwin GOARCH=amd64 ./bootstrap.bash


    git clone git@github.com:apple/swift.git swiftlang/swift ;\
    git clone git@github.com:apple/swift-llvm.git swiftlang/llvm ;\
    git clone git@github.com:apple/swift-clang.git swiftlang/clang ;\
    git clone git@github.com:apple/swift-lldb.git swiftlang/lldb ;\
    git clone git@github.com:apple/swift-cmark.git swiftlang/cmark ;\
    git clone git@github.com:apple/swift-llbuild.git swiftlang/llbuild ;\
    git clone git@github.com:apple/swift-package-manager.git swiftlang/swiftpm ;\
    git clone git@github.com:apple/swift-corelibs-xctest.git swiftlang/swift-corelibs-xctest;\
    git clone git@github.com:apple/swift-corelibs-foundation.git swiftlang/swift-corelibs-foundation ;\
    git clone git@github.com:ninja-build/ninja.git swiftlang/ninja ;\