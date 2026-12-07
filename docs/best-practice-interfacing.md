# Best Practices - Interfacing Between Memory-Safe By Default and Non-Memory-Safe by Default Languages

While new software is increasingly being written in memory safe by default languages, there are billions of existing lines of code written in non-memory safe by default languages. Targeted rewrites of highly used, highly vulnerable software components may be necessary and beneficial to the safety of the Open Source ecosystem, but we do not advocate for mass rewrites of all existing code written in non-memory safe by default languages.

It is and will continue to be necessary for software written in memory safe by default languages to interact with software written in non-memory safe by default languages through foreign function interfaces (FFI). FFI is one of the primary uses for unsafe blocks within memory safe-by-default languages (for example Rust).

## General

* separate all FFIs into a separate crate/module/package so that it can be audited in isolation. All exported symbols from that crate/module/package should be memory safe. [Source](https://github.com/ossf/Memory-Safety/issues/36#issuecomment-2477083785)

## Python

## Rust

* Follow [Foreign Function Interface guidance in The Rustnomicon](https://doc.rust-lang.org/nomicon/ffi.html)
* Use the [bindgen](https://crates.io/crates/bindgen) crate
* Use the [cbindgen](https://crates.io/crates/cbindgen) crate
* Use the [cxx](https://crates.io/crates/cxx) crate
* Monitor the Rust Foundation's [Rust/C++ interop initiative](https://github.com/rustfoundation/interop-initiative)

## Go

* Follow the [pointer passing rules in the cgo documentation](https://pkg.go.dev/cmd/cgo#hdr-Passing_pointers). A Go pointer passed to C must not point to memory that holds unpinned Go pointers, and C code must not keep a copy of it after the call returns unless the memory is pinned.
* To let C hold a reference to a Go value across calls, pass a [`runtime/cgo.Handle`](https://pkg.go.dev/runtime/cgo#Handle) instead of a pointer, and call `Delete` once C no longer holds the handle. Use [`runtime.Pinner`](https://pkg.go.dev/runtime#Pinner) only when C must keep a Go pointer.
* Memory allocated with `C.malloc` or `C.CString` is not managed by the garbage collector and must be released with `C.free`.
* Keep the runtime pointer checks enabled. `GODEBUG=cgocheck=1` is the default; do not set it to `0` outside of benchmarking. Build test binaries with `GOEXPERIMENT=cgocheck2` for complete checking. The checks can be bypassed through `unsafe`, so they do not replace review of the cgo code.
* Run `go vet`, which includes the [cgocall analyzer](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/cgocall) for detecting some violations of the pointer passing rules.
* Keep `import "C"` in its own small package (see General) and do not expose C types in its exported API, because the same C type is a different Go type in each package.

## .NET

* Follow .NET's [Native interoperability best practices](https://learn.microsoft.com/dotnet/standard/native-interop/best-practices)

Recommended APIs and tooling

* Use source generation whenever possible for interop

  * Prefer source-generated `LibraryImport` to `DllImport` for C functions calls
  * Prefer source-generated `GeneratedComInterface` and `GeneratedComClass` to `ComImport` for COM interop
  
* When targeting the Win32 API, use [CsWin32](https://github.com/microsoft/CsWin32) to help define correct function signatures

## JavaScript

## Java

* Avoid using the legacy Java Native Interface (JNI) APIs. If needed, prefer the newer Foreign Function & Memory (FFM) APIs introduced in Java 22.
* Monitor or prevent JNI API occurrences (e.g. uses of the `native` keyword or calls to `System.load()` or `System.loadLibrary()`) in your code using [static code analysis tools](https://www.baeldung.com/tag/static-analysis).
* If using JNI is your only option, follow all the same best practices as you would with a [non memory-safe language](best-practice-non-memory-safe-by-default-languages.md).
* Always enable the [-Xcheck:jni JVM option](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/clopts002.html#CHDHCBBG) to activate additional validation of JNI functions' arguments. Even if your code does not use JNI, your third-party dependencies might (JDBC drivers are a common example).
* The [-verbose:jni JVM option](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/clopts002.html#CHDCHGEE) can also be useful to detect or troubleshoot JNI issues but beware of the potential performance as it could cause a lot of extra log messages if JNI is heavily used in your application.
