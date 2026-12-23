# xv6

This repository contains starter code and instructions for xv6 labs.

## Branches

| Branch | Contents             | Purpose  | Assignees |
|--------|----------------------|----------|-----------|
| main   | General instructions | Overview | [Youssef Samy](https://github.com/y-samy) |
| pgtbl  | Page-table lab       | Assigned | [Youssef Samy](https://github.com/y-samy), [Mohamed Eltahhan](https://github.com/Mohamed-Eltahhan) |
| fs     | Large-file lab       | Assigned (Bonus) | [Abdelaziz Galal](https://github.com/Abdelaziz-Islam-Galal), [Mina Youssef](https://github.com/minawashere) |
| cow    | Upstream xv6 branch  | Upstream | |

## Lab goals

### Page tables — branch `pgtbl` 

- Inspect a process's page-table mappings and explain their permissions.
- Provide a read-only shared page containing the process ID.
- Implement vmprint() to display the page-table tree.

### File system — branch `fs`

- Extend xv6 to support larger files using doubly-indirect blocks.
- Your implementation must support writing and reading 65,803 data blocks
and correctly free allocated blocks when files are deleted or truncated.


## Workflow

1. Switch to the assigned lab branch
1. Implement and test one change at a time
1. Commit your work regularly
1. Run the relevant tests to check your work
1. Run `usertests -q` before submission to check that existing OS behavior still works.
1. Run the grader to check your score before submission


## Setup and dependencies

> [!CAUTION]
> These setup instructions override the lab's instructions for improved compatibility with more Linux distributions

You may run the labs in one of three ways:
- Through the devcontainer provided under each lab's `.devcontainer/` directory. Consult your IDE's help pages for information on how to open devcontainers. This is compatible with any container engine running on any major operating system. No nested virtualization support is needed
- Through an `ubuntu:26` system or container (eg. under bootc or distrobox) with the `Containerfile` found under the `.devcontainer/` directory for each lab
- Manually installing the following packages (modified from the lab for compatibility with Ubuntu 26.04) for your matching Ubuntu or Debian system, or installing the equivalent packages for your distribution of choice:

```sh
apt install git python3 python3-pip python3-venv bc build-essential perl gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu qemu-system-misc gdb-multiarch qemu-system-riscv
```

## Build and run

- To run the xv6 kernel
```bash
make clean
make qemu
```

Inside xv6, run the test for your assigned lab:

- `pgtbl` branch: `pgtbltest`
- `fs` branch: `bigfile`


Run the regression tests inside xv6:

```text
usertests -q
```

To exit QEMU, press Ctrl+A, release, then press X.

To run the lab grader, exit QEMU and run this in your Linux terminal:

```bash
make grade
```

Some tests intentionally fail on the starter because the required
features have not been implemented yet.