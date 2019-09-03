# Using Phobos

The basic installation process and usage is described by [README.md](https://github.com/cea-hpc/phobos/blob/master/doc/README.md).

# Compiling

These instructions describe how to compile Phobos on CentOS 7.

## Dependencies

An always up-to-date dependency list can be retrieved from the [Phobos specfile](https://github.com/cea-hpc/phobos/blob/master/phobos.spec.in).

Build dependencies:

- `postgresql94-devel` (from EPEL or any version compatible with Postgres 9.4)
- `glib2-devel >= 2.28`
- `python-devel`
- `jansson-devel >= 2.5`
- `libini_config-devel`
- `openssl-devel`
- `libattr-devel`
- `sg3_utils-devel`

Runtime (and test) dependencies:

- `postgresql94-server` (from EPEL or any version compatible with Postgres 9.4)
- `postgresql94-contrib`
- `glib2 >= 2.28`
- `jansson`
- `libini_config`
- `openssl`
- `libattr`
- `python`
- `python-argparse`
- `python-yaml`
- `clustershell`
- `python-psycopg2`  

## Compilation

```bash
$ ./autogen.sh
$ ./configure.sh
$ make
```

# Testing

TODO