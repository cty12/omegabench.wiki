## Table of Contents

1. [Install dependencies](#install-dependencies)
2. [Install and configure Apache](#install-and-configure-apache-with-php)
3. [Install Mongoose](#install-and-configure-mongoose-as-web-server)

## Install dependencies

Install via package manager, such as `dnf` in modern Fedoras:

```sh
dnf install tar wget # required when using Fedora mininal installation
dnf install gcc make
dnf install pcre-devel
dnf install libxml2-devel
dnf install xz       # for testing xz and tar
```

Add environment variable `OMEGA_HOME` to shell configuration script, for example, `.bashrc` or `.zshrc`.

```sh
export OMEGA_HOME="your/preferred/dir/here"
```

## Install and configure Apache (with PHP)

![Apache logo](imgs/logos/apache.png)

### How-to

Run the below commands and the *scripts* will sort it out.
```sh
cd $OMEGA_HOME/apache-httpd
./download-compile-apache.sh
```

### Run the server (manually)

```sh
$OMEGA_HOME/apache-httpd/install/bin/apachectl -f conf/httpd.conf -k start
```

The server will start to run on **port 7000**.

### Sample output

#### Compile

![compile-apache](imgs/compile-apache-with-php-output-centos.png)

#### Test the availability of the server

![test](imgs/test-php-sample-output.png)

## Install and configure Mongoose (as web server)

![Mongoose](imgs/logos/mongoose.png)

### How-to

```sh
cd $OMEGA_HOME/mongoose
./download-compile-mongoose.sh
```

### Run the server manually

Add the configuration of mongoose to the `mg.conf` file in the `mongoose/` directory.

```sh
$OMEGA_HOME/mongoose/mongoose $OMEGA_HOME/mongoose/mg.conf
```

The server will start to run on **port 7000**.

### Sample output

#### Compile

![compile-mongoose](imgs/compile-mongoose-output.png)

#### Test the availability of the server

Same as the one of [Apache httpd](#test-the-availability-of-the-server) as they are all http servers.
