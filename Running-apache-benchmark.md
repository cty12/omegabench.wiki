## Table of contents

1. [Installing dependencies](#installing-dependencies)
2. [Apache benchmark](#apache-benchmark)
3. [Configuration](#configuration)
4. [Running tests](#running-tests)

## Installing dependencies

Install via package manager, such as `dnf` in modern Fedoras.

Requires root privilege.

```sh
dnf install python
dnf install python-termcolor, python-matplotlib, python-prettytable
```

If you are on CentOS / RHEL there is probably no python-termcolor package in the EXTRA repository. The workaround is to install via `pip`:

```sh
yum install python-pip
pip install termcolor
```

Add environment variable `OMEGA_HOME` to shell configuration script, for example, `.bashrc` or `.zshrc`.

## Apache benchmark

Apache benchmark can be used to test the performance of HTTP servers, such as Apache httpd or Mongoose.

You should build Apache httpd first and `ab` is installed to `$OMEGA_HOME/apache-httpd/install/bin/ab`.

## Configuration

The configuration file is in the `$OMEGA_HOME/tests/configs` directory. They are in `json` format.

You should write your own `ab-tests-config.json` before running the tests. The sample is:

```json
{
  "ab": "$OMEGA_HOME/apache-httpd/install/bin/ab",
  "num_req": 128,
  "concurrency": 8,
  "port": 7000,
  "ip_addr": [
    "127.0.0.1"
  ]
}
```

## Running tests

### How-to

```sh
cd $OMEGA_HOME/tests
./run-ab-tests.py
```

### Sample output

![apachebench](imgs/apachebench-sample-output.png)
