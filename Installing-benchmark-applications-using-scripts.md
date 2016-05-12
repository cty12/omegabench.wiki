## Install dependencies

Install via package manager, such as `dnf` in modern Fedoras:

```sh
dnf install pcre-devel
dnf install libxml2-devel
```

Add environment variable `OMEGA_HOME` to shell configuration script, for example, `.bashrc` or `.zshrc`. 

```sh
export OMEGA_HOME="your/preferred/dir/here"
```

## Install and configure Apache (with PHP)

### How-to

Run the below commands and the *scripts* will sort it out. 
```sh
cd $OMEGA_HOME/apache-httpd
./download-compile-apache.sh
```

### Sample output

TBA