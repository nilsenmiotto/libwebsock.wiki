## Prerequisites
* [libevent][1]
* [openssl][2] (optional)
* libevent_openssl (optional)

The library requires [libevent][1].  If you would like your server application to accept secure connections using SSL you must also have the [openssl][2] library and libevent_openssl.  libevent_openssl is made
available as a part of the libevent package.  It comes as a separate library so that one does not have
to link against OpenSSL if SSL is not required.

## Obtaining

To obtain the latest development version from github, simply run the following command:
```bash
git clone git://github.com/payden/libwebsock.git
```

You can download the distribution version [here][3].  You would then run the following to extract it:
```bash
tar -xvzf libwebsock-1.0.4.tar.gz
```

## Building

If you cloned the source from github, the following commands must be run to build and install.  If
you received a package ready for distribution, you need not run autogen.sh.
```bash
./autogen.sh
./configure && make && sudo make install
```

The configure script should determine whether or not both prerequisites for SSL support are available
and build appropriately.  If you would like to force libwebsock to *NOT* build SSL support, supply the
--without-ssl argument to configure as follows:
```bash
./configure --without-ssl
```
Once you have built and installed libwebsock, you must link any programs you write that use it against
the library.
```bash
gcc -g -O2 -o your_server_program your_server_program.c -lwebsock
```

  [1]: http://libevent.org
  [2]: http://openssl.org
  [3]: http://paydensutherland.com/libwebsock-1.0.4.tar.gz