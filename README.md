# FreeTDS

Container images with the command line tools of [FreeTDS](https://www.freetds.org/), an open source client for Microsoft SQL Server and Sybase ASE (now SAP ASE). `tsql` opens a SQL prompt, `bsqldb` runs SQL scripts, and `freebcp` copies tables to and from text files. FreeTDS is compiled from the release tarball on Ubuntu and Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when FreeTDS publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the FreeTDS project. Report problems with the image in this repository and FreeTDS bugs at [FreeTDS/freetds](https://github.com/FreeTDS/freetds/issues).

## Quick start

Open a SQL prompt on a server, with its name or IP address in place of `<server>`. `tsql` asks for the password when `-P` is not given:

```sh
docker run --rm -it ghcr.io/randomcontainers/freetds -H <server> -p 1433 -U <user>
```

Type a statement, then `go` on a line of its own to send it. `quit` ends the session.

The entrypoint runs `tsql` under `tini` in `/work`. Without arguments it prints how FreeTDS was built and where it looks for its configuration (`tsql -C`). The other tools run with `--entrypoint`:

| Tool | Use |
|---|---|
| `tsql` | SQL prompt, and a quick test of a connection |
| `bsqldb` | runs a SQL script from a file or standard input |
| `freebcp` | copies a table or a query result to a file, or a file into a table |
| `datacopy` | copies a table from one server to another |
| `defncopy` | prints the SQL that creates a stored procedure, view or table |
| `fisql` | SQL prompt that works like Sybase's `isql` |

## Running scripts

`bsqldb` reads SQL from standard input or from `-i <file>`. Rows go to standard output and column names to standard error, so the output can be piped on. `-t` sets the column separator and `-q` leaves out the column names and the row counts:

```sh
echo 'select name, database_id from sys.databases' | docker run --rm -i --entrypoint bsqldb \
  ghcr.io/randomcontainers/freetds -S <server>:1433 -U <user> -P <password> -t , -q
```

`bsqldb` does not quote values that contain the separator. An SQL error above severity 10 ends the script, with the severity as the exit code.

`-P <password>` is visible in the process list and the shell history. `tsql`, `bsqldb`, `freebcp` and `defncopy` also take `-P -`, which reads the password from the first line of standard input:

```sh
docker run --rm -i -v "$PWD:/work:ro" --entrypoint bsqldb \
  ghcr.io/randomcontainers/freetds -S <server>:1433 -U <user> -P - -i report.sql < password.txt
```

## Copying tables

`freebcp` exports a table to a file, here with tabs between the columns and one row per line (`-c`):

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint freebcp \
  ghcr.io/randomcontainers/freetds sales.dbo.orders out orders.txt -c -S <server>:1433 -U <user> -P <password>
```

`in` instead of `out` loads the file into the table. With `queryout`, the first argument is a query instead of a table name. `-t` and `-r` set other column and row separators, `-n` uses the server's binary format, `-b` sets the number of rows per batch, and `-e` names a file for rows that could not be loaded.

## Configuration

Servers and connection settings go in `freetds.conf`:

```ini
[global]
	encryption = require
	ca file = system

[sales]
	host = db1.example.com
	port = 1433
	database = sales
```

Mount it over the default file and connect with the section's name:

```sh
docker run --rm -it -v "$PWD/freetds.conf:/usr/local/etc/freetds.conf:ro" \
  ghcr.io/randomcontainers/freetds -S sales -U <user>
```

FreeTDS reads the file named in `FREETDSCONF` first, so with a mounted working directory `-e FREETDSCONF=/work/freetds.conf` does the same. If neither `FREETDSCONF` nor `$FREETDS/etc/freetds.conf` defines the server, it tries `.config/freetds.conf` and `.freetds.conf` in the home directory of the container's user, and then `/usr/local/etc/freetds.conf`. The home directory comes from `/etc/passwd`, not from `HOME`, so these two files are never found when the container runs as a UID that has no entry there. The [user guide](https://www.freetds.org/userguide/freetdsconf.html) lists all settings.

The default file sets `tds version = auto`, which tries TDS 7.4 for SQL Server and then TDS 5.0 for Sybase. Set `tds version` in the server's section, or `-e TDSVER=5.0`, to skip the first attempt.

For a connection that fails, `-e TDSDUMPCONFIG=stderr` prints which files were read and the settings that came out of them. `-e TDSDUMP=stderr` logs the whole session, including the rows.

## Encryption

By default FreeTDS encrypts only the login to SQL Server, unless the server requires encryption for the whole connection, and does not check the server's certificate. Queries and results are then sent unencrypted. These settings in `freetds.conf` change that:

| Setting | Effect |
|---|---|
| `encryption = request` | the default for SQL Server: encrypt the login, and the rest only if the server requires it |
| `encryption = require` | encrypt everything and refuse a server without encryption |
| `encryption = strict` | TDS 8.0, with TLS from the first byte, for SQL Server 2022 and Azure SQL |
| `encryption = off` | no encryption |
| `ca file = system` | check the certificate against the certificate authorities in the image |
| `ca file = /work/ca.pem` | check it against your own certificate authority |

Set both `encryption` and `ca file` for a connection over a network you do not trust. With `ca file` set, the certificate also has to match the `host` name; `strict` implies `ca file = system`. FreeTDS uses the distro's OpenSSL and accepts TLS 1.2 and later.

## Kerberos and domain logins

A user name of the form `DOMAIN\user` logs in with NTLM. Without `-U`, `tsql` logs in with Kerberos and needs a ticket. The image has no `kinit`, so mount a ticket cache and your `krb5.conf` from the host:

```sh
docker run --rm -it --user "$(id -u):$(id -g)" \
  -v "/tmp/krb5cc_$(id -u):/tmp/krb5cc:ro" -v /etc/krb5.conf:/etc/krb5.conf:ro \
  -e KRB5CCNAME=/tmp/krb5cc ghcr.io/randomcontainers/freetds -H <server> -p 1433
```

`<server>` has to be the full host name that the server's Kerberos principal (`MSSQLSvc/<host>:<port>`) uses. This works for file caches only, not for caches in the kernel keyring or in KCM.

## What the tests cover

The images are tested without a real database server. The tests run `tsql`, `bsqldb` and `freebcp` against a small scripted server that sends fixed TDS 7.4 replies: a login, a refused login, a query result, an export and a bulk load. They also check that `encryption = require` refuses a server without TLS and, on Ubuntu, that `strict` works and rejects an unknown certificate. FreeTDS's own unit tests that need no server run during the build.

Not tested here: a real SQL Server or Sybase ASE, TDS 5.0, Kerberos and NTLM logins, and `datacopy` and `defncopy` beyond starting them.

## What is in the image

- `tsql`, `bsqldb`, `freebcp`, `datacopy`, `defncopy` and `fisql` in `/usr/local/bin`. Each has FreeTDS's libraries compiled in.
- `freetds.conf` and `locales.conf` in `/usr/local/etc`, as FreeTDS ships them.

OpenSSL, MIT Kerberos and readline are the Ubuntu or Alpine packages. Not included: the ODBC driver and `bsqlodbc`, the `osql` script, the `tdspool` connection pool, the libraries and headers for compiling other programs, and the man pages. The configure options are in `/usr/local/share/randomcontainers/freetds/buildinfo`.

## Default or slim

FreeTDS's default image adds no other tools, so `latest` and `slim` are the same image, with the contents listed above. Use `latest` to run it and the `slim` tags as a base for your own image.

## Tags

`<version>` is a FreeTDS release such as `1.6.5`. `<minor>` and `<major>` are its shorter forms, `1.6` and `1`, and follow the newest release in that series. Each row lists the default tag and its `slim` twin, which point to the same image.

| Tags | Base |
|---|---|
| `latest`, `slim` | Ubuntu |
| `<version>`, `<version>-slim` | Ubuntu |
| `<minor>`, `<minor>-slim`, `<major>`, `<major>-slim` | Ubuntu |
| `ubuntu`, `slim-ubuntu` | Ubuntu |
| `<version>-ubuntu`, `<version>-slim-ubuntu` | Ubuntu |
| `<minor>-ubuntu`, `<minor>-slim-ubuntu`, `<major>-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04`, `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `slim-alpine` | Alpine |
| `<version>-alpine`, `<version>-slim-alpine` | Alpine |
| `<minor>-alpine`, `<minor>-slim-alpine`, `<major>-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24`, `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current FreeTDS version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are compiled natively on GitHub-hosted runners, without emulation.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` move to each new FreeTDS release and are rebuilt when the base image changes. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/freetds:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends jq \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

With `jq` a script can turn the output of `bsqldb` into JSON. On Alpine, start from `slim-alpine` and use `apk add --no-cache jq`. The entrypoint is `["tini", "--", "tsql"]`; set your own `ENTRYPOINT` if your image runs something else. To pick up new FreeTDS releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

Everything the image adds is under `/usr/local`. `/usr/local/share/randomcontainers/freetds/` holds the version, the source URLs, the build options, the license texts and `runtime-deps`, the list of distro packages FreeTDS needs at run time.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/freetds:latest \
  --repo randomcontainers/freetds --signer-repo randomcontainers/ci
```

The images also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/freetds:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/freetds
```

Each platform image also carries an SPDX SBOM that lists every distro package with its version:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/freetds:latest --format '{{ json .SBOM }}'
```

FreeTDS is compiled here, so it is not in the SBOM and image scanners do not check it. Its version is in `/usr/local/share/randomcontainers/freetds/version`.

FreeTDS publishes no signatures or SHA-256 checksums. The SHA-256 in `package.yml` is the digest GitHub records for the `freetds-<version>.tar.bz2` release asset, and the build checks the archive against it before compiling.

## Updates

The project checks the releases of [FreeTDS/freetds](https://github.com/FreeTDS/freetds/releases) several times a day. FreeTDS sometimes publishes several fix releases within days, so a release is picked up once it is 72 hours old, and at most one version update is made per week. The source tarball is checked against the digest GitHub records for the release asset, the new version and the tarball's SHA-256 are committed to `package.yml`, and the images are rebuilt. Only the newest release by version number is built, so a later fix release of an older series, such as 1.5, is skipped; tags of older versions stay as they were last built.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes and at least every 7 days, so distro security fixes, including those for OpenSSL and Kerberos, reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim \
  --build-arg VERSION=<version> \
  --build-arg SOURCE_SHA256=<sha256 from package.yml> \
  -t freetds:local .
```

Use `Dockerfile.alpine` for the Alpine image. `--build-arg JOBS=<n>` limits the number of parallel compile jobs.

## Licenses

FreeTDS's libraries and most of its tools are under the GNU Library General Public License, version 2 or later (LGPL-2.0-or-later). `defncopy` and `fisql` are under the GNU General Public License, version 2 or later. `tsql` and `fisql` link readline from the distro, which is under the GNU General Public License, version 3 or later, so these two binaries are distributed under GPL-3.0-or-later. Compiled into every tool are a UTF-8 decoder by Bjoern Hoehrmann (MIT), `readpassphrase` from OpenBSD (ISC) and a public domain MD5 implementation. The image's license label is `GPL-2.0-or-later AND LGPL-2.0-or-later AND GPL-3.0-or-later AND MIT AND ISC AND LicenseRef-Public-Domain`.

`/usr/local/share/randomcontainers/freetds/licenses/` holds FreeTDS's `COPYING.txt` and `COPYING_LIB.txt`, `GPL-3` with the text of the GPL version 3, and the notices from the three source files. The other libraries from Ubuntu or Alpine keep their own licenses, for example Apache-2.0 for OpenSSL. The SBOM lists them.

The corresponding source for each image:

- FreeTDS: every version has a GitHub release in this repository, named `v<version>`, with the exact `freetds-<version>.tar.bz2` that was compiled. The build applies no patches. `/usr/local/share/randomcontainers/freetds/source` lists that release and the download URL of the archive.
- Build scripts: this repository at the commit in the image's `org.opencontainers.image.revision` label. The Dockerfiles hold every configure option.
- Ubuntu packages: the source packages on [Launchpad](https://launchpad.net/ubuntu) for the versions listed in the SBOM. `apt-get source <package>=<version>` fetches a version that is still in the Ubuntu archive.
- Alpine packages: Alpine has no source packages. For the versions listed in the SBOM, the source is the APKBUILD and patches in [aports](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.24-stable), branch `3.24-stable`, and the archives on [distfiles.alpinelinux.org](https://distfiles.alpinelinux.org/distfiles/v3.24/).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE), except the license texts in `licenses/`, which keep their own terms.

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
