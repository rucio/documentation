---
id: using_the_client
title: Using the Client
sidebar_position: 3
---

Rucio provides several commands for the end-user. See [executables](bin/rucio.md).
The command line client is called ``rucio``.


## Getting help

To get an overview of the available ``rucio`` subcommands and flags, run:

```bash
rucio --help
```

## Enable command line autocompletion

If you would like to automatically complete ``rucio`` commands, install the
[argcomplete](https://pypi.org/project/argcomplete/) package and run:

```bash
eval "$(register-python-argcomplete rucio)"
```

Next, type ``rucio `` (note the trailing space) and press the <kbd>Tab</kbd>
key to see all available options. To use the autocompletion feature, type enough
letters of a subcommand or flag to uniquely define it and then press
<kbd>Tab</kbd>.

## Getting user information

The first thing you might try is to check who you are:

```bash
$ rucio whoami
status     : ACTIVE
account    : jdoe
account_type : SERVICE
created_at : 2014-01-17T07:52:18
updated_at : 2014-01-17T07:52:18
suspended_at : None
deleted_at : None
email      : jdoe@blahblah.com
```

You can switch between different accounts by setting the `RUCIO_ACCOUNT`
variable:

```bash
$ export RUCIO_ACCOUNT=root
$ rucio whoami
status     : ACTIVE
account    : jdoe
account_type : SERVICE
created_at : 2014-01-17T07:51:59
updated_at : 2014-01-17T07:51:59
suspended_at : None
deleted_at : None
email      : root@blahblah.com
```

If you try to authenticate with an account that is not mapped with your
credentials:

```bash
$ export RUCIO_ACCOUNT=janedoe
$ rucio whoami
cannot get auth_token
2018-01-30 16:50:08,554 ERROR   Cannot authenticate.
Details: x509 authentication failed
2018-01-30 16:50:08,554 ERROR   Please verify that your proxy is \
  still valid and renew it if needed.
```

The VO to authenticate against is set in the configuration file, if you're
running a *multi-VO* instance of Rucio. However you can specify a different VO
as a CLI argument if your credentials map to an account there too:

```bash
$ rucio whoami
status     : ACTIVE
account    : jdoe
account_type : SERVICE
created_at : 2014-01-17T07:52:18
updated_at : 2014-01-17T07:52:18
suspended_at : None
deleted_at : None
email      : jdoe@normalvo.com
```

```bash
$ rucio --vo abc --account root whoami
status     : ACTIVE
account    : root
account_type : SERVICE
created_at : 2014-01-17T07:51:59
updated_at : 2014-01-17T07:51:59
suspended_at : None
deleted_at : None
email      : root@abc.com
```

On an instance with [role-based access control](operator/role_based_access_control.md), the roles of your account
grant you permissions on DIDs. To list your roles, with their period of validity and their permissions:

```bash
rucio role account list --me --detail
```

Each permission applies to the DIDs matching a pattern, e.g. `data:raw*` for the DIDs of the scope `data` whose name starts with `raw`,
and grants one of the following on them:

- `r--` (read): see them in listings, read their metadata, list their content, replicas and rules, download them,
  add your own replication rules on them, and attach them to your collections;
- `rw-` (write): read, and create DIDs and attach DIDs to them. On the DIDs you own, you may also change and delete them;
- `rwd` (delete): write, and change the metadata or the status of (e.g. close), delete or detach the content of any of them, whoever owns them;
- `---` (none): nothing, even if a broader pattern of the same role grants more.

What your roles grant adds up, and the scopes you own stay fully yours.
A permission on a collection does not extend to its content: you only see the files you may read.
Listings only show the DIDs you may read, and reading any other DID is refused with an access denied error.
A file stored inside an archive is downloaded through the archive, so you also need read on the archive,
see [Archives](operator/role_based_access_control.md#archives).
See [DID permissions](operator/role_based_access_control.md#did-permissions) for how the patterns are matched.

## Open ID Connect authentication examples

There are 3 CLI login methods. Two were introduced in order to avoid typing the
password in the Rucio CLI. The default Identity Provider `(IdP)/issuer` is
configured on the side of Rucio server. In case multiple IdPs are supported,
user can specify which one he desires to use by `--oidc-issuer=\<IdP nickname\>`
option (where IdP nickname is the key under which issuers are configured on
Rucio server side in the *idpsecrets.json* file). In the following examples we
assume that user does not want to use the rucio account name specified in the
*rucio.cfg* file on the client side (if so `-a` parameter can be omitted).  If
*auth_type* is specified to be "oidc" in the *rucio.cfg* file, `-S` can be
omitted as well.  Furthermore, we use the same default issuer as configured on
Rucio server side.

1. Login via user's browser + fetch code:

  ```bash
  rucio --account \<rucio_account_name\> --auth-strategy OIDC -v whoami
  ```

1. Login via user's browser + polling Rucio auth server:

  ```bash
  rucio --account \<rucio_account_name\> --auth-strategy OIDC --oidc-polling -v whoami
  ```

1. Automatic login:

  ```bash
  rucio --account \<rucio_account_name\> \
    --auth-strategy OIDC \
    --oidc-user=\<idp_username\> \
    --oidc-password=\<idp_password\> \
    --oidc-auto \
    -v \
    whoami
  ```

We strongly discourage this approach, typing your password in CLI does not
comply with OAuth2/OIDC standard !

If Rucio Server is granted a user both valid access and refresh tokens, it is
also possible to configure Rucio Client to ask Rucio Server for token
refresh. Assuming user used one of the 3 CLI authentication methods above +
requested offline_access in the scope, rucio.cfg file can be configured with the
following parameters in the `[client]` section:

```bash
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

Example of rucio.cfg file configuration with automatic token refresh:

```cfg
[client]

rucio_host = https://\<rucio_host\>:443
auth_host = https://\<rucio_auth_host\>:443
auth_type = oidc
account = \<rucio_account_name\>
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
- the identity of the token (`SUB=\<user sub claim\>, ISS=\<issuer url\>`) is
  assigned to an existing Rucio account (pre-provisioned)

If so, one can directly present the token to the Rucio REST endpoint in the
`X-Rucio-Auth-Token` header, e.g.:

```python
python
import requests
s=requests.session()
your_token=\<your JWT access token string\>
headers={'X-Rucio-Auth-Token': your_token}
address='https://\<Rucio Auth Server Name\>/accounts/guenther'
result=s.get(address, headers=headers, verify=False)
result.text
u'{
  "status": "ACTIVE",
  "account": "guenther",
  "account_type": "USER",
  "created_at": "2019-11-13T13:01:58",
  "suspended_at": null,
  "updated_at": "2019-11-13T13:01:58",
  "deleted_at": null,
  "email": "jaroslav.guenther@gmail.com"
}'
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

Example of a configuration file using multi-RI:

```cfg
[client]
rucio_host = https://\<rucio_host\>:443
auth_host = https://\<rucio_auth_host\>:443
auth_type = oidc
account = \<rucio_account_name\>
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
$ rucio rse list
SITE1_DISK
SITE1_TAPE
SITE2_DISK
SITE2_SCRATCH
SITE3_TAPE
```

If the RSEs are tagged with attributes you can build RSE expressions and query
the sites matching these expressions:

```bash
$ rucio rse list --rses "tier=1&disk=1"
SITE1_DISK
SITE2_DISK
```

## Querying information about DIDs

To list all the possible scopes and the accounts that own them:

```bash
$ rucio scope list
+----------------+-------------+
| SCOPE          | ACCOUNT     |
|----------------+-------------|
| mc             | root        |
| data           | root        |
| user.jdoe      | jdoe        |
| user.janedoe   | janedoe     |
+----------------+-------------+
```

You can query the DIDs matching a certain pattern. It always requires to specify
the scope in which you want to search:

```bash
$ rucio did list user.jdoe:*
+-------------------------------------------+--------------+
| SCOPE:NAME                                | [DID TYPE]   |
|-------------------------------------------+--------------|
| user.jdoe:user.jdoe.test.container.1234.1 | CONTAINER    |
| user.jdoe:user.jdoe.test.container.1234.2 | CONTAINER    |
| user.jdoe:user.jdoe.test.dataset.1        | DATASET      |
| user.jdoe:user.jdoe.test.dataset.2        | DATASET      |
+-------------------------------------------+--------------+
```

You can filter by key/value, e.g.:

```bash
$ rucio did list user.jdoe:* --filter type=CONTAINER
+-------------------------------------------+--------------+
| SCOPE:NAME                                | [DID TYPE]   |
|-------------------------------------------+--------------|
| user.jdoe:user.jdoe.test.container.1234.1 | CONTAINER    |
| user.jdoe:user.jdoe.test.container.1234.2 | CONTAINER    |
+-------------------------------------------+--------------+
```

If you want to resolve a collection (CONTAINER or DATASET) into the list of its
constituents:

```bash
$ rucio did content list user.jdoe:user.jdoe.test.container.1234.1
+------------------------------------+--------------+
| SCOPE:NAME                         | [DID TYPE]   |
|------------------------------------+--------------|
| user.jdoe:user.jdoe.test.dataset.1 | DATASET      |
| user.jdoe:user.jdoe.test.dataset.2 | DATASET      |
+------------------------------------+--------------+
```

## Rules operations

You can create a new rule like this:

```bash
$ rucio rule add user.jdoe:user.jdoe.test.container.1234.1 \
  --lifetime 1209600 \
  --copies 1 \
  --rses "tier=1&disk=1"
a12e5664555a4f12b3cc6991db5accf9
```

The command returns the rule_id of the rule.

You can list the rules for a particular DID:

```bash
$ rucio rule list --did user.jdoe:user.jdoe.test.container.1234.1
ID    ACCOUNT  SCOPE:NAME  STATE[OK/REPL/STUCK]  RSE_EXPRESSION  COPIES  EXPIRES
----  -------  ----------  --------------------  --------------  ------  -------
a...  jdoe     user....    OK[3/0/0]             tier=1&disk=1   1       2018...
b...  janedoe  user....    REPLICATING[4/1/1     tier=1&tape=1   2
4...  mc       user....    OK[3/0/0]             tier=1&tape=1   2
```

The state indicates how many locks (physical replicas of the files) are OK,
Replicating or Stuck

## Accessing files

The command to download DIDs locally is called rucio download. It supports
various sets of option. You can invoke it like this:

```bash
$ rucio download user.jdoe:user.jdoe.test.container.1234.1
2018-02-02 15:13:08,450 INFO    Thread 1/3 : Starting the download of user.jdoe:test.file.2
2018-02-02 15:13:08,451 INFO    Thread 2/3 : Starting the download of user.jdoe:test.file.3
2018-02-02 15:13:08,451 INFO    Thread 3/3 : Starting the download of user.jdoe:test.file.1
2018-02-02 15:13:08,503 INFO    Thread 1/3 : File user.jdoe:test.file.2 trying \
  from SITE1_DISK
2018-02-02 15:13:08,549 INFO    Thread 2/3 : File user.jdoe:test.file.3 trying \
  from SITE2_DISK
2018-02-02 15:13:08,551 INFO    Thread 3/3 : File user.jdoe:test.file.1 trying \
  from SITE1_DISK
2018-02-02 15:13:10,399 INFO    Thread 3/3 : File user.jdoe:test.file.1 \
  successfully downloaded from SITE1_DISK
2018-02-02 15:13:10,415 INFO    Thread 2/3 : File user.jdoe:test.file.3 \
  successfully downloaded from SITE2_DISK
2018-02-02 15:13:10,420 INFO    Thread 3/3 : File user.jdoe:test.file.1 \
  successfully downloaded. 39.247 kB in 1.85 seconds = 0.02 MBps
2018-02-02 15:13:10,537 INFO    Thread 2/3 : File user.jdoe:test.file.3 \
  successfully downloaded. 641.427 kB in 1.87 seconds = 0.34 MBps
2018-02-02 15:13:10,614 INFO    Thread 1/3 : File user.jdoe:test.file.2 \
  successfully downloaded from SITE1_DISK
2018-02-02 15:13:10,633 INFO    Thread 1/3 : File user.jdoe:test.file.2 \
  successfully downloaded. 636.075 kB in 2.11 seconds = 0.3 MBps
----------------------------------
Download summary
----------------------------------------
DID user.jdoe:user.jdoe.test.container.1234.1
Total files :                                 3
Downloaded files :                            3
Files already found locally :                 0
Files that cannot be downloaded :             0
```

## Admin Methods

Rucio also has a variety of administration tools.
They are visible to all users, but unless a user has appropriate permissions as set by the [operator's permission policy package](../operator/policy_packages/policy-package-development#permission-and-schema-modules), they will receive a `AccessDenied` exception.

### Account and identity methods

To create a new account:

```bash
  $ rucio account add jdoe USER --email jdoe@blahblih.com
```

You can choose different types in the list USER, GROUP, SERVICE. Different
policies/permissions can be set depending on the account type.  Once the account
is created, you need to create and attach an identity to this account:

```bash
  $ rucio account identity add jdoe --type X509 \
      --id "CN=jdoe,OU=Users,OU=Organic Units,DC=blih,DC=blah" \
      --email jdoe@blahblih.com
```

The list of possible identity types is X509, GSS, USERPASS, SSH:

```bash
  $ rucio account identity list jdoe
  Identity: CN=jdoe,OU=Users,OU=Organic Units,DC=blih,DC=blah,        type: X509
```

You can set attributes to the users:

```bash
  $ rucio account attribute set --key country --value xyz jdoe
```

And list these attributes:

```bash
  $ rucio account attribute list jdoe
  +---------+-------+
  | Key     | Value |
  |---------+-------|
  | country | xyz   |
  +---------+-------+
```

You can also list all the accounts matching a certain attribute using the filter
option:

```bash
  $ rucio account list --filter "country=xyz"
  jdoe
```

To set the quota for one account on a given RSE:

```bash
  $ rucio account limit set jdoe --rse SITE2_SCRATCH --bytes 10000000000000
  Set account limit for account jdoe on RSE SITE2_SCRATCH: 10.000 TB
  $ rucio account limit list jdoe --rse SITE2_SCRATCH
+----------------+---------+-----------+--------------+
| RSE            | USAGE   | LIMIT     | QUOTA LEFT   |
|----------------+---------+-----------+--------------|
| SITE2_SCRATCH  | 0.000 B | 10.000 TB | 10.000 TB    |
+----------------+---------+-----------+--------------+
```

Limits can also be set for RSE Expressions rather than single RSEs by using the `--locality` argument.

```bash
  $ rucio account limit set jdoe --rse rse_type=DISK --bytes 10000000000000 --locality global
  Set account limit for account jdoe on rse_type=DISK: 10.000 TB
  $ rucio account limit list jdoe
+----------------+---------+-----------+--------------+
| RSE            | USAGE   | LIMIT     | QUOTA LEFT   |
|----------------+---------+-----------+--------------|
| SITE2_SCRATCH  | 0.000 B | 10.000 TB | 10.000 TB    |
+----------------+---------+-----------+--------------+
+------------------+---------+-----------+--------------+
| RSE EXPRESSION   | USAGE   | LIMIT     | QUOTA LEFT   |
|------------------+---------+-----------+--------------|
| rse_type=DISK    | 0.000 B | 10.000 TB | 10.000 TB    |
+------------------+---------+-----------+--------------+
```

### Scope methods

To create a new scope:

```bash
  $ rucio scope add user.jdoe --account jdoe
```

Only the owner of the scope or privileged users can write into the scope.

### RSE methods

To create a new RSE:

```bash
  $ rucio rse add SITE2_SCRATCH
```

To add a RSE attribute:

```bash
  $ rucio rse attribute set SITE2_SCRATCH --key country --value xyz
```

To check an RSE attribute:

```bash
  $ rucio rse attribute list SITE2_SCRATCH
  country: xyz
```

### Replica methods

To declare bad (i.e. corrupted or lost replicas):

```bash
  $ rucio replica state update bad --reason "File corrupted" https://path/to/lost/file
```
