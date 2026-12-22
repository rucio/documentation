---
id: using_the_client
title: Using the Client
sidebar_position: 3
---

Rucio provides several commands for the end-user. See [executables](bin/rucio.md).
The command line client is called ``rucio``.

## Prerequisites

- A Rucio client, version 42 or later,
  [set up and authenticated](setting_up_the_rucio_client.md) against a Rucio
  instance, for example the
  [development environment](../operator/setting_up_demo.md).
- The transfer library your RSE uses, needed for `rucio upload` and
  `rucio download`. Many RSEs use GFAL, whose Python bindings (`gfal2`) are not
  installed with `pip install rucio-clients`.
- A user account with a scope you can write to and an RSE where you have quota.
  The [Admin Methods](#admin-methods) section needs an account with admin
  rights (for example `root`).
- These variables, used by the commands on this page:

  ```bash
  export RUCIO_SCOPE=user.$USER    # a scope you can write to
  export RUCIO_RSE=YOUR_RSE        # an RSE where you have quota
  ```

[Creating test data](#creating-test-data) uploads two small files that the
later sections use, and [Clean up](#clean-up) removes them again.

## Getting help

To get an overview of the available ``rucio`` subcommands and flags, run:

```bash
rucio --help
```

## Getting user information

The first thing you might try is to check who you are:

```bash
rucio whoami
```

```text
account    : root
account_type : SERVICE
email      : None
deleted_at : None
updated_at : 2026-12-08T13:13:04
suspended_at : None
status     : ACTIVE
created_at : 2026-12-08T13:13:04
```

If your credentials are mapped to more than one account, you can choose the
account by setting the `RUCIO_ACCOUNT` variable:

```bash
RUCIO_ACCOUNT=YOUR_OTHER_ACCOUNT rucio whoami
```

If the account is not mapped to your credentials, authentication fails:

```text
2026-12-17 13:54:00,970 ERROR   Cannot authenticate.
Details: CannotAuthenticate: Cannot authenticate to account janedoe with given credentials
```

If you're running a *multi-VO* instance of Rucio, the VO to authenticate
against is set in the configuration file. You can specify a different VO as a
CLI argument if your credentials map to an account there too:

```bash
rucio --vo YOUR_VO --account YOUR_ACCOUNT whoami
```

## Open ID Connect authentication examples

There are two CLI login methods, and neither needs your password on the command
line. The default Identity Provider (IdP, or issuer) is configured on the Rucio
server. If the server supports several IdPs, choose one with
`--oidc-issuer IDP_NICKNAME`, where `IDP_NICKNAME` is the key under which the
issuer is configured in the server's *idpsecrets.json* file. The examples below
give the account explicitly; if *rucio.cfg* on the client side already sets
`account`, you can leave out `--account`. If *rucio.cfg* sets *auth_type* to
"oidc", you can leave out `--auth-strategy` as well. The examples use the
default issuer configured on the server.

1. Login via user's browser + fetch code:

  ```bash
  rucio --account YOUR_ACCOUNT --auth-strategy oidc -v whoami
  ```

1. Login via user's browser + polling Rucio auth server:

  ```bash
  rucio --account YOUR_ACCOUNT --auth-strategy oidc --oidc-polling -v whoami
  ```

If Rucio Server is granted a user both valid access and refresh tokens, it is
also possible to configure Rucio Client to ask Rucio Server for token
refresh. Assuming user used one of the CLI login methods above +
requested offline_access in the scope, rucio.cfg file can be configured with the
following parameters in the `[client]` section:

```cfg
[client]
auth_oidc_refresh_active = true
auth_oidc_refresh_before_exp = 20
```

`auth_oidc_refresh_active` is false by default. If set to true, the Rucio Client
will be following up token expiration timestamp. As soon as the current time
gets to `auth_oidc_refresh_before_exp` minutes (20 min default) before token
expiration, Rucio Client will ask Rucio Server for token refresh with every
command. If the token has been refreshed in the recent 5 min already once, the
same one will be returned (protection on the Rucio Server side). If the
presented token has been refreshed automatically on the Rucio Server side by a
oauth_manager daemon run, it will return this existing new token. If the
presented token is invalid/expired/does not have refresh token in the DB, no
refresh will be attempted.

Example of rucio.cfg file configuration with automatic token refresh (a
template: replace the upper-case values):

```cfg
[client]

rucio_host = https://YOUR_RUCIO_HOST:443
auth_host = https://YOUR_RUCIO_AUTH_HOST:443
auth_type = oidc
account = YOUR_ACCOUNT
oidc_audience = rucio
oidc_scope = openid profile offline_access
oidc_issuer = wlcg
auth_oidc_refresh_active = true
auth_oidc_refresh_before_exp = 20
```

Then, you should be able to do simply:

```bash
rucio -v whoami
```

and follow the instruction for first log-in with your browser. New token will be
requested before the current expires if a user types a rucio command within
`auth_oidc_refresh_before_exp` minutes before the expiry.  Note: If user does
not use Rucio Client within `auth_oidc_refresh_before_exp` minutes before token
expires, it will be necessary to re-authenticate asking for a new offline_access
token.

If a user wishes to authenticate with Rucio using a JSON web token not issued
via the Rucio login mechanisms (CLI, WebUI), one has to make sure that:

- The token scope claim is no less than the minimum scope (e.g. 'openid
  profile') required by the Rucio Auth server (configured there in the rucio.cfg
  file).
- same as above is true for the use of audience claim
- token issuer is known to Rucio Authentication server
- the identity of the token (`SUB=USER_SUB_CLAIM, ISS=ISSUER_URL`) is
  assigned to an existing Rucio account (pre-provisioned)

If so, one can directly present the token to the Rucio REST endpoint in the
`X-Rucio-Auth-Token` header, e.g.:

```python
import requests

RUCIO_HOST = 'YOUR_RUCIO_HOST'
ACCOUNT = 'YOUR_ACCOUNT'
TOKEN = 'YOUR_JWT_ACCESS_TOKEN'
CA_CERT = 'YOUR_CA_CERT'  # the ca_cert from your rucio.cfg

response = requests.get(
    f'https://{RUCIO_HOST}/accounts/{ACCOUNT}',
    headers={'X-Rucio-Auth-Token': TOKEN},
    verify=CA_CERT,
)
print(response.json())
```

```text
{'account': 'root', 'account_type': 'SERVICE', 'email': None, 'deleted_at': None, 'updated_at': '2026-12-08T13:13:04', 'suspended_at': None, 'status': 'ACTIVE', 'created_at': '2026-12-08T13:13:04'}
```

There is also an option to specify a `auth_token_file_path` in the `client`
section of the rucio.cfg file. Rucio Client will then store and search for
user's token saved in such file:

```cfg
[client]
auth_token_file_path = /path/to/token/file
```

## Multi host configuration

Some setups may want to call two Rucio servers in parallel. This could be two experiments wanting to share data stored in similar way.

To enable the functionality a configuration is needed for each Rucio server
being accessed. The primary config file needs to have values for `multi_host_commands`
and `multi_host_servers`. `multi_host_commands` should contain a comma separated list
with commands that will be called on all servers and multi_host_servers should contain
comma separated list of section names. The configuration should also contain a section
with a value for `config_file`. The call will be repeated for using each of these
configuration files. The path can be the path of the original config file.

Example of a configuration file using multi-RI (a template: replace the
upper-case values):

```cfg
[client]
rucio_host = https://YOUR_RUCIO_HOST:443
auth_host = https://YOUR_RUCIO_AUTH_HOST:443
auth_type = oidc
account = YOUR_ACCOUNT
oidc_audience = rucio
oidc_scope = openid profile offline_access
oidc_issuer = wlcg
multi_host_commands = whoami, ping, list, download
multi_host_servers = server 1, server 2

[server 1]
config_file = /opt/rucio/etc/rucio.cfg

[server 2]
config_file = /opt/rucio/etc/rucio_other_server.cfg
```

## Querying basic information about RSEs

You can query the list of available RSEs:

```bash
rucio rse list
```

```text
WEB1
XRD1
XRD2
XRD3
```

You can also list only the RSEs that match an
[RSE expression](../started/concepts/rse_expressions.md), for example all disk
RSEs:

```bash
rucio rse list --rses "rse_type=DISK"
```

## Creating test data

The next sections work on two small test files in a dataset. Create the files
and upload them to your RSE. `TEST_ID` makes the names unique, so you can run
the page more than once:

```bash
export TEST_ID=$(date +%s)
mkdir -p /tmp/rucio-test
for i in 1 2; do
  dd if=/dev/urandom of=/tmp/rucio-test/test.file.$i.$TEST_ID bs=1024 count=1024
done
rucio upload /tmp/rucio-test/test.file.*.$TEST_ID \
  --rse $RUCIO_RSE --scope $RUCIO_SCOPE --lifetime 86400
```

`rucio upload` names each file's DID after the file name, for example
`$RUCIO_SCOPE:test.file.1.$TEST_ID`, and creates a rule for it that expires
after one day (`--lifetime` is in seconds). Then create a dataset and attach
the files to it:

```bash
rucio did add $RUCIO_SCOPE:test.dataset.$TEST_ID --type dataset
rucio did content add \
  $RUCIO_SCOPE:test.file.1.$TEST_ID $RUCIO_SCOPE:test.file.2.$TEST_ID \
  --to-did $RUCIO_SCOPE:test.dataset.$TEST_ID
```

## Querying information about DIDs

To list all the possible scopes and the accounts that own them:

```bash
rucio scope list
```

```text
+------------------+-----------+
| SCOPE            | ACCOUNT   |
|------------------+-----------|
| mock             | jdoe      |
| archive          | root      |
| test             | root      |
+------------------+-----------+
```

You can query the DIDs matching a certain pattern. It always requires to specify
the scope in which you want to search:

```bash
rucio did list "$RUCIO_SCOPE:*.$TEST_ID"
```

```text
+------------------------------+--------------+
| SCOPE:NAME                   | [DID TYPE]   |
|------------------------------+--------------|
| test:test.dataset.1797515645 | DATASET      |
+------------------------------+--------------+
```

`rucio did list` returns only collections (datasets and containers) by default.
You can filter by key/value: use `--filter type=file` to list only files, or
`--filter type=all` to list files and collections:

```bash
rucio did list "$RUCIO_SCOPE:*.$TEST_ID" --filter type=file
```

```text
+-----------------------------+--------------+
| SCOPE:NAME                  | [DID TYPE]   |
|-----------------------------+--------------|
| test:test.file.1.1797515645 | FILE         |
| test:test.file.2.1797515645 | FILE         |
+-----------------------------+--------------+
```

If you want to resolve a collection (CONTAINER or DATASET) into the list of its
constituents:

```bash
rucio did content list $RUCIO_SCOPE:test.dataset.$TEST_ID
```

```text
+-----------------------------+--------------+
| SCOPE:NAME                  | [DID TYPE]   |
|-----------------------------+--------------|
| test:test.file.1.1797515645 | FILE         |
| test:test.file.2.1797515645 | FILE         |
+-----------------------------+--------------+
```

## Rules operations

You can create a new rule like this:

```bash
rucio rule add $RUCIO_SCOPE:test.dataset.$TEST_ID \
  --copies 1 --rses $RUCIO_RSE --lifetime 86400
```

The command returns the rule_id of the rule:

```text
9fb59bba801345729fb9a4593ae5454c
```

You can list the rules for a particular DID:

```bash
rucio rule list --did $RUCIO_SCOPE:test.dataset.$TEST_ID
```

```text
ID                                ACCOUNT    SCOPE:NAME                    STATE[OK/REPL/STUCK]    RSE_EXPRESSION    COPIES    SIZE    EXPIRES (UTC)        CREATED (UTC)
--------------------------------  ---------  ----------------------------  ----------------------  ----------------  --------  ------  -------------------  -------------------
9fb59bba801345729fb9a4593ae5454c  root       test:test.dataset.1797515645  OK[2/0/0]               XRD1              1         N/A     2026-12-18 13:54:22  2026-12-17 13:54:22
```

The state indicates how many locks (physical replicas of the files) are OK,
Replicating or Stuck.

## Accessing files

The command to download DIDs locally is called rucio download. It supports
various sets of option. You can invoke it like this:

```bash
rucio download $RUCIO_SCOPE:test.dataset.$TEST_ID --dir /tmp/rucio-test/download
```

It downloads the files into a directory named after the dataset, and ends with
a summary:

```text
...
2026-12-17 13:54:26,461 INFO    Thread 0/2: File test:test.file.1.1797515645 successfully downloaded. 1.049 MB in 0.15 seconds = 6.99 MBps
2026-12-17 13:54:26,499 INFO    Thread 1/2: File test:test.file.2.1797515645 successfully downloaded. 1.049 MB in 0.15 seconds = 6.99 MBps
----------------------------------
Download summary
----------------------------------------
DID test:test.dataset.1797515645
Total files (DID):                            2
Total files (filtered):                       2
Downloaded files:                             2
Files already found locally:                  0
Files that cannot be downloaded:              0
```

## Clean up

Remove the dataset's rule and the local files:

```bash
rucio rule remove $RUCIO_SCOPE:test.dataset.$TEST_ID --rses $RUCIO_RSE
rm -r /tmp/rucio-test
```

`rucio rule remove` makes the rule expire within an hour. The rules that
`rucio upload` created for the two files expire after the one day set with
`--lifetime`; Rucio can then delete the files.

## Admin Methods

Rucio also has a variety of administration tools.
They are visible to all users, but unless a user has appropriate permissions as set by the [operator's permission policy package](../operator/policy_packages/policy-package-development#permission-and-schema-modules), they will receive a `AccessDenied` exception.

The examples in this section create an account and an RSE. Choose their names
first:

```bash
export NEW_ACCOUNT=testuser       # the account to create
export NEW_RSE=TEST_SCRATCH       # the RSE to create
```

Rucio keeps the names of removed accounts and RSEs, so to run this section
again on the same instance, choose new names.

### Account and identity methods

To create a new account:

```bash
rucio account add $NEW_ACCOUNT USER --email $NEW_ACCOUNT@example.com
```

You can choose different types in the list USER, GROUP, SERVICE. Different
policies/permissions can be set depending on the account type.  Once the account
is created, you need to create and attach an identity to this account:

```bash
rucio account identity add $NEW_ACCOUNT --type X509 \
  --id "CN=$NEW_ACCOUNT,OU=Users,DC=example,DC=com" \
  --email $NEW_ACCOUNT@example.com
```

The list of possible identity types is X509, GSS, USERPASS, SSH, OIDC:

```bash
rucio account identity list $NEW_ACCOUNT
```

```text
Identity: CN=testuser,OU=Users,DC=example,DC=com,   type: X509
```

You can set attributes to the users:

```bash
rucio account attribute set $NEW_ACCOUNT --key country --value xyz
```

And list these attributes:

```bash
rucio account attribute list $NEW_ACCOUNT
```

```text
+---------+---------+
| Key     | Value   |
|---------+---------|
| country | xyz     |
+---------+---------+
```

You can also list all the accounts matching a certain attribute using the filter
option:

```bash
rucio account list --filter "country=xyz"
```

```text
testuser
```

### Scope methods

To create a new scope:

```bash
rucio scope add user.$NEW_ACCOUNT --account $NEW_ACCOUNT
```

Only the owner of the scope or privileged users can write into the scope.

### RSE methods

To create a new RSE:

```bash
rucio rse add $NEW_RSE
```

To add a RSE attribute:

```bash
rucio rse attribute set $NEW_RSE --key country --value xyz
```

To check an RSE attribute:

```bash
rucio rse attribute list $NEW_RSE
```

```text
TEST_SCRATCH: True
country: xyz
```

### Account limit methods

To set the quota for one account on a given RSE:

```bash
rucio account limit set $NEW_ACCOUNT --rse $NEW_RSE --bytes 10TB
```

Limits can also be set for RSE Expressions rather than single RSEs by using the `--locality` argument.

```bash
rucio account limit set $NEW_ACCOUNT --rse "country=xyz" --bytes 10TB \
  --locality global
rucio account limit list $NEW_ACCOUNT
```

```text
Set account limit for account testuser on RSE country=xyz: 10.000 TB
+--------------+---------+-----------+--------------+
| RSE          | USAGE   | LIMIT     | QUOTA LEFT   |
|--------------+---------+-----------+--------------|
| TEST_SCRATCH | 0.000 B | 10.000 TB | 10.000 TB    |
+--------------+---------+-----------+--------------+
+------------------+---------+-----------+--------------+
| RSE EXPRESSION   | USAGE   | LIMIT     | QUOTA LEFT   |
|------------------+---------+-----------+--------------|
| country=xyz      | 0.000 B | 10.000 TB | 10.000 TB    |
+------------------+---------+-----------+--------------+
```

### Replica methods

To declare bad (i.e. corrupted or lost) replicas, give their PFNs. You can find
a replica's PFN with `rucio replica list file SCOPE:NAME --pfns`:

```bash
PFN="YOUR_REPLICA_PFN"
rucio replica state update bad $PFN --reason "File corrupted"
```

### Clean up the admin examples

Remove the RSE and the account (scopes can't be removed):

```bash
rucio rse remove $NEW_RSE
rucio account remove $NEW_ACCOUNT
```
