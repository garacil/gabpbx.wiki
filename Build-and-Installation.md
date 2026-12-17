# Build And Installation

This page documents the normal source build for GABPBX.

Do not edit generated `configure` or make scripts for a normal build. Use the
standard build method.

## Binary packages

From 1.9.12 every release ships amd64 packages on its
[GitHub release page](https://github.com/garacil/gabpbx/releases), with `SHA256SUMS`:

| Distribution | Package | Install |
| --- | --- | --- |
| Debian 12, Debian 13 | `gabpbx_<version>-1.debian12_amd64.deb`, `.debian13` | `apt install ./gabpbx_…deb` |
| Ubuntu 22.04, Ubuntu 24.04 | `gabpbx_<version>-1.ubuntu22.04_amd64.deb`, `.ubuntu24.04` | `apt install ./gabpbx_…deb` |
| RHEL 9, AlmaLinux 9, Rocky Linux 9 | `gabpbx-<version>-1.el9.x86_64.rpm` | `dnf install epel-release && dnf install ./gabpbx-…rpm` |

Each is built and tested in its own distribution. What a package does:

- installs GABPBX under `/usr` (`/usr/sbin/gabpbx`, modules in `/usr/lib/gabpbx/modules`) and its
  own build of Sofia-SIP in `/usr/lib/gabpbx/lib`, found through an rpath, so the distribution's
  `libsofia-sip-ua` is never used;
- installs the sample configuration in `/etc/gabpbx`, kept on upgrade, with `modules.conf`
  loading `chan_sofia` and not `chan_sip` (both register the `SIP` channel type; swap the two
  `noload` lines at its end to use `chan_sip`);
- creates the `gabpbx` system user and the `gabpbx.service` systemd unit, **not enabled**: edit the
  configuration, then `systemctl enable --now gabpbx`;
- carries no sound files: install the prompts and music on hold you want under `/var/lib/gabpbx`.

Builds are generic for the architecture (`BUILD_NATIVE` off). For any other distribution, build
from source as below.

## Base Build

```sh
./configure
make menuselect
make
make install
```

For an already configured tree, this is also valid:

```sh
make install
```

`make install` builds pending objects first and then installs them.

For first-time lab installs only:

```sh
make samples
```

Be careful: `make samples` can overwrite existing files under `/etc/gabpbx`.

## Parallel Build

Use lowercase `-j`:

```sh
make -j$(nproc)
```

Uppercase `-J` is not the GNU make parallel-build option.

On a **freshly unpacked or cloned tree**, run the clean check and the generated headers alone
first. `make` runs `make clean` when `.lastclean` is missing, and in a parallel build that clean
runs at the same time as the compilation and deletes fresh objects (`cannot find X.o`):

```sh
make menuselect.makeopts
make cleantest
make main/version.c include/gabpbx/version.h include/gabpbx/build.h \
     include/gabpbx/buildopts.h defaults.h makeopts.embed_rules
make -j$(nproc)
```

**Binaries for other machines:** `BUILD_NATIVE` is on by default in `menuselect` and adds
`-march=native`, which ties the binaries to the CPU of the build machine. Turn it off when the
build runs anywhere else:

```sh
menuselect/menuselect --disable BUILD_NATIVE menuselect.makeopts
```

**Compilers:** from 1.9.11 the tree builds with GCC 11 to 14 (Debian 12 and 13, Ubuntu 22.04 and
24.04, RHEL 9). Before it, the bundled editline only configured with GCC 14.

## Debian 13 Install Recipe

This recipe was validated on Debian 13 with source trees in `/opt`:

```text
/opt/sofia-sip
/opt/gabpbx
```

Install the build tools and the common module dependencies used by a practical
`chan_sofia` installation:

```sh
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y \
  build-essential autoconf automake libtool-bin pkg-config git \
  libopus-dev libsrtp2-dev libspandsp-dev libpq-dev libxml2-dev \
  libsqlite3-dev libssl-dev zlib1g-dev uuid-dev libncurses-dev \
  libedit-dev libcurl4-openssl-dev libjansson-dev libspeex-dev \
  libspeexdsp-dev libogg-dev libvorbis-dev libasound2-dev libgsm1-dev \
  unixodbc-dev libldap2-dev libsnmp-dev
```

Verify the important dependencies:

```sh
for p in opus libsrtp2 spandsp libpq libxml-2.0 sqlite3 openssl zlib; do
  pkg-config --exists "$p" && echo "OK $p $(pkg-config --modversion "$p")"
done
```

Build and install Sofia-SIP first:

```sh
cd /opt/sofia-sip
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:/usr/local/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
```

If the Sofia-SIP checkout is missing autotools auxiliary files such as
`compile`, `missing`, `install-sh`, `config.guess`, or `config.sub`, generate
them using the upstream bootstrap script:

```sh
./bootstrap.sh
```

Then build and install:

```sh
./configure --prefix=/usr/local
make -j$(nproc)
make install
ldconfig
pkg-config --modversion sofia-sip-ua
```

The expected Sofia-SIP package version from the validated Debian 13 build was:

```text
2.1.2
```

Build and install GABPBX:

```sh
cd /opt/gabpbx
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:/usr/local/lib/x86_64-linux-gnu/pkgconfig:$PKG_CONFIG_PATH
./configure
make menuselect.makeopts
menuselect/menuselect --enable chan_sofia menuselect.makeopts
menuselect/menuselect --enable codec_opus menuselect.makeopts
make -j$(nproc)
make install
```

Do not run `make samples` on a production server unless you intentionally want
to overwrite existing configuration under `/etc/gabpbx`.

Verify installed binaries and modules:

```sh
gabpbx -V
find /usr/lib /usr/local/lib -path '*/gabpbx/modules/*' \( -name chan_sofia.so -o -name codec_opus.so \) -ls
ldd /usr/lib/gabpbx/modules/chan_sofia.so | grep -E 'sofia|not found'
ldd /usr/lib/gabpbx/modules/codec_opus.so | grep -E 'opus|not found'
```

Expected successful checks include:

```text
GABpbx 1.3.1 (chan_sofia)
libsofia-sip-ua.so.0 => /usr/local/lib/libsofia-sip-ua.so.0
libopus.so.0 => /lib/x86_64-linux-gnu/libopus.so.0
```

## Required Source File: default.exports

`default.exports` is required by module link rules when GNU ld version scripts
are used. The file contains:

```text
{
	local:
		*;
};
```

The rule in `Makefile.rules` calls:

```text
build_tools/make_linker_version_script
```

That helper needs `default.exports` as the default symbol visibility script. If
the file is missing, builds can fail with:

```text
cp: cannot stat '/opt/gabpbx/default.exports': No such file or directory
make[1]: *** [Makefile.rules:134: chan_agent.so] Error 1
```

The repository must track `default.exports`. `.gitignore` should ignore
generated `*.exports` files but explicitly allow the base file:

```gitignore
*.exports
!default.exports
```

## chan_sofia Build

`chan_sofia` requires Sofia-SIP installed in the layout used by the current
make rules:

```text
/usr/local/include/sofia-sip-1.13
/usr/local/lib
```

Library:

```text
lsofia-sip-ua
```

### Install Sofia-SIP From the Packages

The Sofia-SIP release GABPBX is built against ships binary packages too, on its
[GitHub release page](https://github.com/garacil/sofia-sip/releases/tag/v2.1.2), with `SHA256SUMS`:

| Distribution | Package | Install |
| --- | --- | --- |
| Debian 12, Debian 13 | `sofia-sip_2.1.2-1.debian12_amd64.deb`, `.debian13` | `apt install ./sofia-sip_…deb` |
| Ubuntu 22.04, Ubuntu 24.04 | `sofia-sip_2.1.2-1.ubuntu22.04_amd64.deb`, `.ubuntu24.04` | `apt install ./sofia-sip_…deb` |
| RHEL 9, AlmaLinux 9, Rocky Linux 9 | `sofia-sip-2.1.2-1.el9.x86_64.rpm` | `dnf install ./sofia-sip-…rpm` |

Each installs exactly what the source build below installs, in the same place: the library
and its GLib binding in `/usr/local/lib`, the headers in `/usr/local/include/sofia-sip-1.13`,
the pkg-config files and the tools (`sip-options`, `sip-date`, `sip-dig`, `stunc`, `localinfo`,
`addrinfo`). That is the layout the GABPBX build expects, and the distribution's own
`libsofia-sip-ua` packages are left alone. The `.rpm` adds `/usr/local/lib` to the library search
path; on RHEL 9 set `PKG_CONFIG_PATH=/usr/local/lib/pkgconfig` to use pkg-config. With EPEL
enabled it has the same name as EPEL's `sofia-sip` 1.13.17 and replaces it.

The GABPBX binary packages do not need it: they carry their own copy.

### Install Sofia-SIP From Source

`chan_sofia` builds against Sofia-SIP's NUA API, from our fork rather than the distribution's
package.
GABPBX is built and tested against **[Sofia-SIP v2.1.2](https://github.com/garacil/sofia-sip/releases/tag/v2.1.2)**,
published in [garacil/sofia-sip](https://github.com/garacil/sofia-sip) (a fork of
[freeswitch/sofia-sip](https://github.com/freeswitch/sofia-sip)) — a **warning-clean build** of Sofia-SIP 2.1.2
that compiles absolutely clean on GCC 14 and OpenSSL 3 (zero warnings, no ABI change, soname `0.6.0`) and, on a host with
several addresses, sends each new request from the address the route picks, as `chan_sip` does.
2.1.2 fixes the WebSocket reader (WS and WSS) and the use of the OpenSSL error queue (WSS and TLS): with 2.1.1
and before, the close of one client's connection could make the server drop another client's connection.
Download and compile **that release** into `/usr/local` (`pkg-config --modversion sofia-sip-ua` reports `2.1.2`):

```sh
# download the v2.1.2 release source and build it
wget https://github.com/garacil/sofia-sip/archive/refs/tags/v2.1.2.tar.gz
tar xzf v2.1.2.tar.gz
cd sofia-sip-2.1.2
./autogen.sh             # generate ./configure (the release source ships without it; ./bootstrap.sh also works)
./configure --prefix=/usr/local
make
make install
ldconfig
```

Or fetch the same release with git, if you prefer:

```sh
git clone https://github.com/garacil/sofia-sip.git
cd sofia-sip
git checkout v2.1.2  # the release chan_sofia is built + tested against (warning-clean on GCC 14 / OpenSSL 3)
./autogen.sh             # generate ./configure on a fresh clone (./bootstrap.sh also works)
./configure --prefix=/usr/local
make && make install && ldconfig
```

If you already have a Sofia-SIP checkout elsewhere, build it from that path
instead - only the install prefix (`/usr/local`) matters to the GABPBX build.

### Missing Sofia-SIP Header Error

If Sofia-SIP is not installed, `chan_sofia` fails like this:

```text
[CC] chan_sofia.c -> chan_sofia.o
chan_sofia.c:120:10: fatal error: sofia-sip/nua.h: No such file or directory
  120 | #include <sofia-sip/nua.h>
      |          ^~~~~~~~~~~~~~~~~
compilation terminated.
make[1]: *** [/opt/gabpbx/Makefile.rules:108: chan_sofia.o] Error 1
make: *** [Makefile:369: channels] Error 2
```

This means the compiler cannot find Sofia-SIP headers. The missing header comes
from Sofia-SIP's NUA API:

```text
sofia-sip/nua.h
```

After installing Sofia-SIP, verify:

```sh
test -f /usr/local/include/sofia-sip-1.13/sofia-sip/nua.h
test -f /usr/local/lib/libsofia-sip-ua.so || test -f /usr/local/lib/libsofia-sip-ua.a
ldconfig -p | grep sofia-sip-ua
```

Then run the normal GABPBX build again:

```sh
cd /opt/gabpbx
./configure
make menuselect
make -j$(nproc)
make install
```

Inside `make menuselect`, enable `chan_sofia` before running the final build:

```text
Channel Drivers -> chan_sofia
```

Runtime rule:

```ini
noload => chan_sip.so
load => chan_sofia.so
```

Do not load `chan_sip` and `chan_sofia` together.

## Opus Build

`codec_opus` requires `libopus` and `pkg-config`.

Debian/Ubuntu package:

```sh
apt install libopus-dev pkg-config
```

Enable:

```text
Codec Translators -> codec_opus
```

The **Ogg Opus file format** (`format_ogg_opus`, `.opus` files, since 1.9.0) additionally
needs **libogg**: install `libogg-dev` before `./configure` and check that it reports
`OGG=1` (`grep ^OGG build_tools/menuselect-deps`); without it the module is silently left
out of the build. At run time the box needs `libogg0` and `libopus0`. With `autoload=no`
add `load => format_ogg_opus.so` to `modules.conf`. `opus-tools` (`opusinfo`, `opusdec`)
is optional and only used to verify files.

```sh
apt install libogg-dev            # build
apt install libogg0 libopus0      # run time (usually already present)
```

Verify after startup:

```text
*CLI> module show like opus
*CLI> opus show
```

## Other Common Optional Dependencies

Install only the libraries needed by the modules you select in `menuselect`.
Common useful packages on Debian/Ubuntu:

```sh
apt install build-essential pkg-config ncurses-dev libssl-dev zlib1g-dev
apt install libxml2-dev libsqlite3-dev libpq-dev unixodbc-dev
apt install libopus-dev libsrtp2-dev libspandsp-dev
apt install libspeex-dev libspeexdsp-dev
```

Module mapping:

| Dependency | Used by |
| --- | --- |
| Sofia-SIP source installed to `/usr/local` | `chan_sofia` |
| `libopus-dev` | `codec_opus` |
| `libsrtp2-dev` and `res_srtp.so` | SRTP/encryption |
| `libspandsp-dev` | fax/T.38 support through SpanDSP modules |
| `libpq-dev` | PostgreSQL realtime/CDR/CEL modules |
| `unixodbc-dev` | ODBC realtime/CDR/CEL/function modules |
| `libsqlite3-dev` | SQLite realtime/CDR modules |
| `libspeex-dev`, `libspeexdsp-dev` | Speex codec and DSP functions |

## Useful Build Checks

```sh
test -f default.exports
test -d /usr/local/include/sofia-sip-1.13
test -f /usr/local/lib/libsofia-sip-ua.so || test -f /usr/local/lib/libsofia-sip-ua.a
pkg-config --libs opus
```

## Runtime Verification

```text
*CLI> core show version
*CLI> module show
*CLI> module show like sofia
*CLI> module show like opus
*CLI> sip show settings
*CLI> sip show peers
```

## Debian 13 systemd Service

GABPBX can run under a native systemd unit on Debian 13. Install this file as
`/etc/systemd/system/gabpbx.service`:

```ini
[Unit]
Description=GABPBX PBX
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/var/lib/gabpbx
RuntimeDirectory=gabpbx
RuntimeDirectoryMode=0755
ExecStart=/usr/sbin/gabpbx -f
ExecReload=/usr/sbin/gabpbx -rx 'core reload'
ExecStop=/usr/sbin/gabpbx -rx 'core stop now'
Restart=on-failure
RestartSec=5
TimeoutStopSec=30
LimitNOFILE=65536
LimitCORE=infinity

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```sh
systemd-analyze verify /etc/systemd/system/gabpbx.service
systemctl daemon-reload
systemctl enable gabpbx
systemctl start gabpbx
systemctl status gabpbx
```

Useful service checks:

```sh
systemctl is-enabled gabpbx
systemctl is-active gabpbx
gabpbx -rx 'core show version'
journalctl -u gabpbx -n 40 --no-pager
```

Module loading is still controlled by GABPBX configuration. For `chan_sofia`,
make sure `modules.conf` does not load `chan_sip.so` at the same time:

```ini
noload => chan_sip.so
load => chan_sofia.so
```
