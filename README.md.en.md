(README in English)

# An mruby fork that implements unix-dependent features

## Features

  * Improvements added to language core
    * Array : ``#uniq`` ``#flatten`` etc.
    * Kernel : ``.require`` ``.system`` ``.rand``
      * see https://github.com/iij/mruby/wiki/require (Japanese) for the details of ``require`` and ``load``
      * ``.rand``/``.srand`` is a simple implementation based on rand(3) in stdlib.
    * Regexp : regular expression literals, ``#sub`` ``#match`` ``$1``...``$9`` etc.
    * String : ``#sub`` ``#scan`` ``#strip`` etc.

  * Extension Modules
   * digest : secure hash ``Digest::MD5`` ``Digest::SHA1`` ``Digest::SHA256`` ``Digest::HMAC`` and more.
   * dir : directory manipulation ``Dir``
   * env : environmental variable ``ENV``
   * errno : error number for library or system call ``Errno`` ``SystemCallError`` ``Errno::Exxx``
   * io : handling I/O and files ``File`` ``IO``
   * ipaddr : utility about IP address ``IPAddr``
   * pack : ``Array#pack`` ``String#unpack``
   * process : Unix process ``Process``
   * socket : socket API ``TCPSocket`` ``UDPSocket`` and more.
   * syslog : interface to syslog(3) family ``Syslog``

Library reference is here: http://iij.github.com/mruby/lib/
(classes/methods with highlight are implemented).

## Branch Policy

 * master : tracking upstream (mruby/mruby), synchronized every morning.
 * iij : our main development branch, based on master and includes a lot of improvements we made.
 * pr-hogehoge : branches solely to make pull-requests, based on master (not iij).  we make a pr-hogehoge branch for each pull-request we send.

## Tests for unix-dependent features

If you want to run tests for unix-dependent features, try the following command:

```
$ ./test/posix/all.sh
```
 * test reports on a variety of platforms are available: http://iij.github.com/mruby/report/
   * current targets: CentOS6/i386, CentOS6/x86_64, MacOS10.?/ppc, MacOS10.?/x86_64, NetBSD5/i386, NetBSD5/amd64, OpenBSD5.1/i386, OpenBSD5.1/amd64, Ubuntu/i386, Ubuntu/x86_64

## Sample Applications

There are sample applications in the ``app`` directory.
Each sample application uses enhancements from our repository.

## License

This software is licensed under the same license terms of the original mruby.

## Acknowledgement
 * We use a part of code in following repository as Regexp literals.
    * https://github.com/junjis0203/mruby