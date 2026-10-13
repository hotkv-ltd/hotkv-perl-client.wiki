This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-perl-client#readme). The README is the full guide and is always the most current.

## Install

From a checkout or an unpacked distribution tarball:

```
perl Makefile.PL
make
make test
make install
```

(`cpanm HotKV` works once a release has been uploaded to PAUSE; until then
install from the tarball: `cpanm HotKV-1.0.0.tar.gz`.)

Tested with HotKV server v0.3.0. Perl 5.16 or newer.

The SDK has no mandatory runtime dependencies beyond core Perl 5.16+
modules (`IO::Socket::INET`, `IO::Select`, `Digest::SHA`,
`Time::HiRes`, `Scalar::Util`, ...). `IO::Socket::SSL` is only required if
you connect with TLS.

## Quick start

```perl
use HotKV;

my $kv = HotKV->new(url => 'hotkv://127.0.0.1:6379');

$kv->set('greeting', 'hello world');
print $kv->get('greeting'), "\n";

$kv->hset('user:1', 'name', 'Ada', 'role', 'engineer');
print $kv->hget('user:1', 'name'), "\n";

$kv->close;
```
