# xv6

This repository contains starter code and instructions for xv6 labs.

### Important Note

Don't clone this repo. Use template to make your own private repo to keep your changes on a remote repository.

## Repository branches

| Branch | Contents |
|--------|----------|
| main | General instructions |
| fs | Large-file lab |
| pgtbl | Page-table lab |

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

1. Select **Use this template → Create a new repository**.
2. Choose **Private** and enable **Include all branches**.
3. Clone that private repo
4. Switch to the assigned lab branch
5. Implement and test one change at a time
6. Commit your work regularly
7. Run the relevant tests to check your work
8. Run `usertests -q` before submission to check that existing OS behavior still works.
9. Run the grader to check your score before submission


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

## Policy

- Complete these labs independently
- Do not use AI tools to generate solution code
- Do not copy solution code from online resources or other students
- Keep your solution repository private to prevent others from accessing or copying your work
