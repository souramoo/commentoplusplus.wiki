Commento is a Go-based application that uses PostgreSQL for the backend database. One of the benefits of Go is that it produces statically linked binaries that require no runtime environments (other than the operating system itself) or dependencies. This greatly simplifies distribution, deployment, and upgrades.

# System Requirements

The Go programming language supports a fairly wide range of operating systems and hardware architectures; if you are covered in there, then there's a good chance things will work for you.

## Hardware requirements

Commento is pretty lightweight, but we recommend having at least 64 MB of free RAM and at least 30 MB of free disk space. This does not include the requirements for running the PostgreSQL server. You may, of course, choose to use a separate server or a cloud provider for the PostgreSQL database.

Commento has been verified to be working on the following hardware architectures: amd64, x86
Software requirements

To run Commento, you will need access to a PostgreSQL database version 9.6 or later. There aren't any other software requirements, unless you're compiling from source.

# Supported operating systems
## Linux

Nearly every Linux distribution should be able to run Commento, as long as there's an accessible PostgreSQL server.

Occasionally, using release binaries might not work if you use a C library version different from the one the release binary was compiled in or a different `libc` implementation altogether (`glibc`, `musl`, or something else). In that case, you may be required to compile from source for your system. Compiling for your architecture should be simple enough.

Commento has been verified to be working on the following distributions: Arch Linux, Debian 9.12

## *BSD

No data available yet. Please consider editing this document with your discoveries.

## macOS

No data available yet. Please consider editing this document with your discoveries.

## Windows

No data available yet. Please consider editing this document with your discoveries.