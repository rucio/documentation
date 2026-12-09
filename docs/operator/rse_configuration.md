# RSE Configuration Guide

This section provides an overview of Rucio Storage Elements (RSEs) from an operator's perspective, covering setup, configuration, and best practices.

The Rucio Storage Elements (RSEs) are the fundamental storage endpoints in a Rucio deployment. They represent physical or logical storage locations where data files are stored.

## Prerequisites

- A Rucio client, version 42 or later,
  [set up and authenticated](../user/setting_up_the_rucio_client)
  against a Rucio instance, for example the
  [development environment](setting_up_demo).
- An account with admin rights (for example `root`): adding RSEs, protocols,
  attributes, distances and account limits needs admin rights.
- These variables, used by the commands on this page:

  ```bash
  export RUCIO_ACCOUNT=root        # gets quota on the new RSEs
  export RUCIO_SCOPE=test          # a scope your account can write to
  export RUCIO_FTS=YOUR_FTS_URL    # e.g. https://fts.example.com:8446
  ```

The examples create the RSEs `POSIX_RSE`, `WEBDAV_RSE`, `EXAMPLE_DISK_RSE`,
`EXAMPLE_TAPE_RSE` and `EXPERIMENT_TAPE_RSE`. The POSIX example runs as it is.
The WebDAV, Disk and Tape examples need your storage endpoint: set the
`YOUR_...` placeholders at the top of each example. [Clean up](#clean-up)
removes everything the page creates.

## RSE Configuration Concepts
Before diving into the setup methods, it's important to understand the main concepts that define RSE configuration:

### RSE Settings vs Attributes

Rucio distinguishes between **RSE settings** (properties of the RSE itself) and **RSE attributes** (key-value metadata).

**RSE Settings** (configured via `rucio rse update` or `Client.update_rse()`):
- `rse_type`: Defines whether the RSE is `DISK` or `TAPE` (defaults to `DISK`)
- `deterministic`: Boolean controlling whether RSE uses deterministic file paths
- Geographic fields: `city`, `country_name`, `latitude`, `longitude`, `region_code`, `time_zone`

More can be found in the [RSE Settings configuration page](configuration_parameters/#rse-settings).

**RSE Attributes** (configured via `rucio rse attribute set` or `Client.add_rse_attribute()`):
- `verify_checksum`: Boolean controlling checksum verification
- `lfn2pfn_algorithm`: Algorithm name for generating physical paths on **deterministic RSEs** (defaults to `lfn2pfn_algorithm_default` from policy config if not set)
- `naming_convention`: Algorithm name for generating physical file names on **non-deterministic RSEs** (typically tape systems)
- `fts`: FTS endpoint URL (required only if using FTS for third-party transfers)
- `archive_timeout`: Timeout for tape archival completion
- Storage characteristics, transfer policies, monitoring endpoints

:::danger[Important Configuration Notes]
1. **RSE Type**: Set via `rucio rse update RSE_NAME --key rse_type --value TAPE` (not as an attribute). Defaults to `DISK` if omitted.
2. **FTS Endpoint**: Only required if your deployment uses FTS for transfers. Set as an attribute: `rucio rse attribute set RSE_NAME --key fts --value https://fts.example.com:8446`
3. **LFN2PFN Algorithm**: Must be set as an RSE attribute during initial setup. This is effectively immutable and should be chosen carefully based on whether your RSE is deterministic.
:::

An exhaustive list of RSE attributes can be found in the [configuration parameters page](configuration_parameters/#rse-attributes).

### Protocols

Protocols define the methods clients use to access data on an RSE. Each protocol specifies:
- **Scheme**: The access protocol (e.g., `https`, `root`, `davs`, see [RSE Protocols Documentation](https://rucio.cern.ch/documentation/html/transfer_protocols/posix.html) for more information)
- **Hostname/Port**: Network endpoint for the storage system
- **Prefix**: Base path for file storage
- **Implementation**: Python class handling protocol operations
- **Domains**: Separate configurations for local (LAN) and remote (WAN) access
- **Operations**: Supported operations (read, write, delete, third-party copy)

Multiple protocols can be configured for a single RSE, allowing different access methods for different use cases.

### Account Limits

Account limits (also called quotas) control how much storage space a Rucio account can consume on a specific RSE. Limits are:
- Set per account per RSE
- Specified in bytes (or as `infinity` for unlimited)
- Enforced by Rucio's replication rules and placement decisions

Without appropriate limits, accounts cannot create replicas on an RSE.

---

## RSE Setup Methods

There are two primary methods for setting up RSEs in Rucio:

1. **Command Line Interface (CLI)**: Using the `rucio` CLI tool
2. **Python API**: Using the Rucio core Python library

Both methods achieve the same result. Choose the method that best fits your workflow.

### Method 1: Using the Rucio CLI

The CLI approach is straightforward and suitable for interactive setup or shell scripts.

**Basic workflow** (a template: replace the upper-case placeholders; the
[examples](#rse-configuration-examples) below are ready to run):

```bash
# 1. Add the RSE
rucio rse add RSE_NAME

# 2. Set RSE type
rucio rse update RSE_NAME --key rse_type --value DISK  # or TAPE

# 3. Set attributes
rucio rse attribute set RSE_NAME --key ATTRIBUTE_NAME --value ATTRIBUTE_VALUE

# 4. Add protocol(s)
rucio rse protocol add RSE_NAME --hostname HOSTNAME --scheme SCHEME --prefix /PATH \
  --port PORT --impl IMPLEMENTATION \
  --domain-json '{"wan": {"read": 1, "write": 1, "delete": 1}, "lan": {"read": 1, "write": 1, "delete": 1}}'

# 5. Set account limits
rucio account limit set ACCOUNT_NAME --rse RSE_NAME --bytes QUOTA
```

### Method 2: Using the Python Client API

The Python Client API is the recommended approach for automation, complex configurations, or when integrating with other Python tools.

**Basic workflow** (a template: replace the upper-case placeholders):

```python
#!/usr/bin/env python
from rucio.client.client import Client

# Initialize client
client = Client()

# 1. Add the RSE
client.add_rse(rse='RSE_NAME', rse_type='DISK')  # or rse_type='TAPE'

# 2. Set attributes
client.add_rse_attribute(rse='RSE_NAME', key='lfn2pfn_algorithm', value='identity')

# 3. Add protocol
params = {
    'scheme': 'https',
    'hostname': 'HOSTNAME',
    'port': PORT,
    'prefix': '/PATH',
    'impl': 'rucio.rse.protocols.gfal.Default',
    'domains': {
        'lan': {'read': 1, 'write': 1, 'delete': 1},
        'wan': {'read': 1, 'write': 1, 'delete': 1,
                'third_party_copy_read': 1, 'third_party_copy_write': 1}
    }
}
client.add_protocol('RSE_NAME', params)

# 4. Set account limits
client.set_account_limit(account='ACCOUNT_NAME', rse='RSE_NAME', bytes_=QUOTA, locality='local')
```

---

## RSE Configuration Examples

### FILE/POSIX RSEs

:::warning
POSIX RSEs use the `file://` protocol and require direct filesystem access. They work when the Rucio server and clients can access the same filesystem path (e.g., via a shared mount). They are suitable for testing, single-node deployments, or when all components share a filesystem.
:::

**Using CLI:**

```bash
# Add the RSE, named POSIX_RSE
rucio rse add POSIX_RSE

# Set backend type
rucio rse attribute set POSIX_RSE --key backend_type --value POSIX

# Configure storage usage monitoring
rucio rse attribute set POSIX_RSE --key storage_usage_tool \
  --value 'rucio.rse.protocols.posix.Default.getSpace'

# Add protocol
rucio rse protocol add POSIX_RSE --hostname localhost \
  --scheme file --prefix /tmp/rucio/posix-rse \
  --impl rucio.rse.protocols.posix.Default \
  --domain-json '{"lan": {"read": 1, "write": 1, "delete": 1}, "wan": {"read": 1, "write": 1, "delete": 1}}'

# Set account limits
rucio account limit set $RUCIO_ACCOUNT --rse POSIX_RSE --bytes infinity
```

**Testing the RSE:**

Upload a small file with a 60-second rule lifetime, check its replica and
download it again:

```bash
export TEST_FILE=rse-test-$(date +%s).txt
echo "Rucio RSE test" > /tmp/$TEST_FILE
rucio upload --rse POSIX_RSE --scope $RUCIO_SCOPE --lifetime 60 /tmp/$TEST_FILE
rucio replica list file $RUCIO_SCOPE:$TEST_FILE
rucio download --dir /tmp/rse-test $RUCIO_SCOPE:$TEST_FILE
```

`rucio replica list file` shows the replica on `POSIX_RSE`:

```text
+---------+-------------------------+------------+-----------+------------------------------------------------------------------------------------+
| SCOPE   | NAME                    | FILESIZE   | ADLER32   | RSE: REPLICA                                                                       |
|---------+-------------------------+------------+-----------+------------------------------------------------------------------------------------|
| test    | rse-test-1796731836.txt | 15.000 B   | 297b04f7  | POSIX_RSE: file://localhost/tmp/rucio/posix-rse/test/ae/21/rse-test-1796731836.txt |
+---------+-------------------------+------------+-----------+------------------------------------------------------------------------------------+
```

---

### WebDAV RSEs

WebDAV RSEs provide remote access where external clients need to upload and download files.

#### Rucio Configuration

**Using CLI:**

```bash
RUCIO_RSE_NAME="WEBDAV_RSE"
HOST="YOUR_WEBDAV_HOST"
PORT="YOUR_WEBDAV_PORT"       # e.g. 443
PREFIX="YOUR_WEBDAV_PREFIX"   # e.g. /rucio

# Add RSE
rucio rse add $RUCIO_RSE_NAME

# Set RSE type if needed (defaults to DISK)
# rucio rse update $RUCIO_RSE_NAME --key rse_type --value DISK

# Set attributes
rucio rse attribute set $RUCIO_RSE_NAME --key lfn2pfn_algorithm --value identity
rucio rse attribute set $RUCIO_RSE_NAME --key fts --value $RUCIO_FTS
rucio rse attribute set $RUCIO_RSE_NAME --key greedyDeletion --value true
rucio rse attribute set $RUCIO_RSE_NAME --key verify_checksum --value false

# Add davs protocol
rucio rse protocol add $RUCIO_RSE_NAME --hostname $HOST \
  --scheme davs --prefix $PREFIX --port $PORT \
  --impl rucio.rse.protocols.gfal.Default \
  --domain-json '{"wan": {"read": 1, "write": 1, "delete": 1, "third_party_copy_read": 1, "third_party_copy_write": 1}, "lan": {"read": 1, "write": 1, "delete": 1}}'

# Set account limits
rucio account limit set $RUCIO_ACCOUNT --rse $RUCIO_RSE_NAME --bytes infinity
```

**Using Python Client API:**

```python
#!/usr/bin/env python
import os

from rucio.client.client import Client

HOST = 'YOUR_WEBDAV_HOST'
PORT = 443                     # your WebDAV port
PREFIX = 'YOUR_WEBDAV_PREFIX'  # e.g. /rucio

# Initialize client
client = Client()

# Add RSE (defaults to DISK type)
client.add_rse('WEBDAV_RSE')

# Set attributes
client.add_rse_attribute(rse='WEBDAV_RSE', key='lfn2pfn_algorithm', value='identity')
client.add_rse_attribute(rse='WEBDAV_RSE', key='fts', value=os.environ['RUCIO_FTS'])
client.add_rse_attribute(rse='WEBDAV_RSE', key='greedyDeletion', value=True)
client.add_rse_attribute(rse='WEBDAV_RSE', key='verify_checksum', value=False)

# Protocol parameters
params = {
    'scheme': 'davs',
    'prefix': PREFIX,
    'hostname': HOST,
    'port': PORT,
    'impl': 'rucio.rse.protocols.gfal.Default',
    'domains': {
        "lan": {
            "read": 1,
            "write": 1,
            "delete": 1,
            "third_party_copy_read": 1,
            "third_party_copy_write": 1
        },
        "wan": {
            "read": 1,
            "write": 1,
            "delete": 1,
            "third_party_copy_read": 1,
            "third_party_copy_write": 1
        }
    }
}

# Setup protocol
client.add_protocol('WEBDAV_RSE', params)

# Set account limits (-1 means unlimited)
client.set_account_limit(account=os.environ['RUCIO_ACCOUNT'], rse='WEBDAV_RSE', bytes_=-1, locality='local')
```

---

### Disk RSEs

Disk RSEs provide fast access to active data and are typically backed by systems like EOS.

**Using CLI:**

```bash
RUCIO_RSE_NAME="EXAMPLE_DISK_RSE"
HOST="YOUR_DISK_HOST"
HTTPS_PORT="YOUR_HTTPS_PORT"   # e.g. 443
ROOT_PORT="YOUR_XROOTD_PORT"   # e.g. 1094
PREFIX="YOUR_DISK_PREFIX"      # If using EOS, note that the path is //eos/your-path

# Create RSE
rucio rse add $RUCIO_RSE_NAME

# Set RSE type and attributes
rucio rse update $RUCIO_RSE_NAME --key rse_type --value DISK
rucio rse attribute set $RUCIO_RSE_NAME --key lfn2pfn_algorithm --value identity
rucio rse attribute set $RUCIO_RSE_NAME --key fts --value $RUCIO_FTS

# Add HTTPS protocol (primary for transfers)
rucio rse protocol add $RUCIO_RSE_NAME --hostname $HOST \
  --scheme https \
  --prefix $PREFIX \
  --port $HTTPS_PORT \
  --impl rucio.rse.protocols.gfal.Default \
  --domain-json '{"wan": {"read": 1, "write": 1, "delete": 1, "third_party_copy_read": 1, "third_party_copy_write": 1}, "lan": {"read": 1, "write": 1, "delete": 1}}'

# Add ROOT protocol (alternative access method)
rucio rse protocol add $RUCIO_RSE_NAME --hostname $HOST \
  --scheme root \
  --prefix $PREFIX \
  --port $ROOT_PORT \
  --impl rucio.rse.protocols.gfal.Default \
  --domain-json '{"wan": {"read": 1, "write": 1, "delete": 1, "third_party_copy_read": 1, "third_party_copy_write": 1}, "lan": {"read": 1, "write": 1, "delete": 1}}'

# Set account limits
rucio account limit set $RUCIO_ACCOUNT --rse $RUCIO_RSE_NAME --bytes infinity
```

**Using Python Client API:**

```python
#!/usr/bin/env python
import os

from rucio.client.client import Client

HOST = 'YOUR_DISK_HOST'
HTTPS_PORT = 443               # your HTTPS port
ROOT_PORT = 1094               # your XRootD port
PREFIX = 'YOUR_DISK_PREFIX'    # If using EOS, note that the path is //eos/your-path

# Initialize client
client = Client()

# Add RSE (defaults to DISK type)
client.add_rse('EXAMPLE_DISK_RSE')

# Set attributes
client.add_rse_attribute(rse='EXAMPLE_DISK_RSE', key='lfn2pfn_algorithm', value='identity')
client.add_rse_attribute(rse='EXAMPLE_DISK_RSE', key='fts', value=os.environ['RUCIO_FTS'])

# Add HTTPS protocol
https_params = {
    'scheme': 'https',
    'hostname': HOST,
    'port': HTTPS_PORT,
    'prefix': PREFIX,
    'impl': 'rucio.rse.protocols.gfal.Default',
    'domains': {
        'lan': {'read': 1, 'write': 1, 'delete': 1},
        'wan': {'read': 1, 'write': 1, 'delete': 1,
                'third_party_copy_read': 1, 'third_party_copy_write': 1}
    }
}
client.add_protocol('EXAMPLE_DISK_RSE', https_params)

# Add ROOT protocol
root_params = {
    'scheme': 'root',
    'hostname': HOST,
    'port': ROOT_PORT,
    'prefix': PREFIX,
    'impl': 'rucio.rse.protocols.gfal.Default',
    'domains': {
        'lan': {'read': 1, 'write': 1, 'delete': 1},
        'wan': {'read': 1, 'write': 1, 'delete': 1,
                'third_party_copy_read': 1, 'third_party_copy_write': 1}
    }
}
client.add_protocol('EXAMPLE_DISK_RSE', root_params)

# Set account limits (-1 means unlimited)
client.set_account_limit(account=os.environ['RUCIO_ACCOUNT'], rse='EXAMPLE_DISK_RSE', bytes_=-1, locality='local')
```

:::info
- Both `https` and `root` protocols are defined for flexibility
- The `identity` algorithm means the scope is appended to the prefix path
- Multiple deployments can share the same prefix if they use different scopes
:::

---

### Tape RSEs

Tape RSEs are used for long-term archival storage with higher latency but larger capacity.

**Using CLI:**

```bash
RUCIO_RSE_NAME="EXAMPLE_TAPE_RSE"
HOST="YOUR_TAPE_HOST"
PORT="YOUR_TAPE_PORT"       # e.g. 443
PREFIX="YOUR_TAPE_PREFIX"   # If using EOS, note that the path is //eos/your-path

# Create RSE
rucio rse add $RUCIO_RSE_NAME

# Set RSE type and attributes
rucio rse update $RUCIO_RSE_NAME --key rse_type --value TAPE
rucio rse attribute set $RUCIO_RSE_NAME --key lfn2pfn_algorithm --value identity
rucio rse attribute set $RUCIO_RSE_NAME --key fts --value $RUCIO_FTS
rucio rse attribute set $RUCIO_RSE_NAME --key archive_timeout --value 86400

# Add HTTPS protocol only (root protocol can cause issues with tape)
rucio rse protocol add $RUCIO_RSE_NAME --hostname $HOST \
  --scheme https \
  --prefix $PREFIX \
  --port $PORT \
  --impl rucio.rse.protocols.gfal.Default \
  --domain-json '{"wan": {"read": 1, "write": 1, "delete": 1, "third_party_copy_read": 1, "third_party_copy_write": 1}, "lan": {"read": 1, "write": 1, "delete": 1}}'

# Set account limits
rucio account limit set $RUCIO_ACCOUNT --rse $RUCIO_RSE_NAME --bytes infinity
```

**Using Python Client API:**

```python
#!/usr/bin/env python
import os

from rucio.client.client import Client

HOST = 'YOUR_TAPE_HOST'
PORT = 443                     # your tape endpoint's port
PREFIX = 'YOUR_TAPE_PREFIX'    # If using EOS, note that the path is //eos/your-path

# Initialize client
client = Client()

# Add RSE with TAPE type
client.add_rse('EXAMPLE_TAPE_RSE', rse_type='TAPE')

# Set attributes
client.add_rse_attribute(rse='EXAMPLE_TAPE_RSE', key='lfn2pfn_algorithm', value='identity')
client.add_rse_attribute(rse='EXAMPLE_TAPE_RSE', key='fts', value=os.environ['RUCIO_FTS'])
client.add_rse_attribute(rse='EXAMPLE_TAPE_RSE', key='archive_timeout', value=86400)

# Add HTTPS protocol
params = {
    'scheme': 'https',
    'hostname': HOST,
    'port': PORT,
    'prefix': PREFIX,
    'impl': 'rucio.rse.protocols.gfal.Default',
    'domains': {
        'lan': {'read': 1, 'write': 1, 'delete': 1},
        'wan': {'read': 1, 'write': 1, 'delete': 1,
                'third_party_copy_read': 1, 'third_party_copy_write': 1}
    }
}
client.add_protocol('EXAMPLE_TAPE_RSE', params)

# Set account limits (-1 means unlimited)
client.set_account_limit(account=os.environ['RUCIO_ACCOUNT'], rse='EXAMPLE_TAPE_RSE', bytes_=-1, locality='local')
```

**Key Differences from Disk RSEs:**
- `rse_type` is set to `TAPE` at creation time
- `archive_timeout` attribute specifies maximum time for file staging (86400 = 24 hours)
- Typically only `https` protocol is defined (avoid `root` protocol for tape)



---

### Setting RSE Attributes

Reference syntax (replace the upper-case placeholders). Setting an attribute
that already exists overwrites it.

Using the `rucio` CLI:

```bash
rucio rse attribute set RSE_NAME --key ATTRIBUTE_NAME --value ATTRIBUTE_VALUE
```

Using the Python Client API:

```python
from rucio.client.client import Client
client = Client()
client.add_rse_attribute(rse='RSE_NAME', key='ATTRIBUTE_NAME', value='ATTRIBUTE_VALUE')
```

---

## Protocols

Protocols define how clients access data on an RSE. Multiple protocols can be defined for the same RSE.
See the [RSE Protocols Documentation](https://rucio.cern.ch/documentation/html/transfer_protocols/posix.html) for a full list of parameters.

### Protocol Priority

The priority values in the `domain-json` determine which protocol operations are enabled:
- Use `1` to enable an operation
- Use `0` to disable an operation
- Omitting an operation key indicates it's not supported

**Example:** For a read-only RSE, set `"write": 0, "delete": 0` in the domains configuration.

### Domain Configuration

```json
{
  "lan": {
    "read": 1,
    "write": 1,
    "delete": 1
  },
  "wan": {
    "read": 1,
    "write": 1,
    "delete": 1,
    "third_party_copy_read": 1,
    "third_party_copy_write": 1
  }
}
```

- `lan`: Local Area Network (same site)
- `wan`: Wide Area Network (remote sites)
- `third_party_copy`: Direct transfers between RSEs via FTS

---

## Account Limits

Account limits control how much space an account can use on an RSE.

### Setting Limits

```bash
# Set unlimited quota for your account
rucio account limit set $RUCIO_ACCOUNT --rse WEBDAV_RSE --bytes infinity

# Set a specific quota (in bytes, or with a unit such as 1TB)
rucio account limit set $RUCIO_ACCOUNT --rse WEBDAV_RSE --bytes 1TB

# Show the limits
rucio account limit list $RUCIO_ACCOUNT --rse WEBDAV_RSE
```

---

## Non-Deterministic RSEs

Non-deterministic RSEs don't follow the standard deterministic logical-to-physical file naming convention. This is most common for tape systems where physical filenames are generated based on file metadata, dataset membership, or other factors beyond just scope and name.

### Key Differences from Deterministic RSEs

**Deterministic RSEs** (typical disk systems):
- Use `lfn2pfn_algorithm` **attribute** to derive physical paths from scope and name alone
- Support both direct uploads and replications
- Physical file path can be computed on-demand from the logical file name
- Example: File `scope:name` → `/storage/rucio/scope/name`

**Non-Deterministic RSEs** (typical tape systems):
- Use `naming_convention` **attribute** to generate physical filenames
- The algorithm may use file metadata, dataset membership, creation time, etc.
- Only support replications (not direct uploads from clients)
- Physical file paths must be registered explicitly when files are replicated
- Example: File might be stored as `/tape/2026/02/03/archive_12345.tar`

### Setup Example

```bash
RUCIO_RSE_NAME="EXPERIMENT_TAPE_RSE"

# Add as non-deterministic RSE
rucio rse add $RUCIO_RSE_NAME --non-deterministic

# Set type and attributes
rucio rse update $RUCIO_RSE_NAME --key rse_type --value TAPE
rucio rse attribute set $RUCIO_RSE_NAME --key naming_convention --value experiment_tape
```

**When to Use:**
- Tape systems with internal file organization requiring metadata-driven naming
- Storage systems that don't support directory structures
- Any storage backend where the physical filename cannot be deterministically computed from LFN alone

:::warning
For non-deterministic RSEs:
1. Physical file paths must be registered explicitly during replication
2. Files cannot be uploaded directly by clients (only via replication)
3. The `naming_convention` attribute must reference a `non_deterministic_pfn` algorithm in your [policy package](policy_packages/policy_packages_overview)
4. Do NOT set the `lfn2pfn_algorithm` attribute on non-deterministic RSEs
:::

---

## Best Practices

### 1. RSE Distance Configuration
RSE distance must be properly configured for transfers to work between RSEs.

:::danger[Critical]
Please ensure to set distances in both directions if transfers are bidirectional.

See the [**related storage documentation**](../started/concepts/rucio_storage_element/#distances-between-rses) for more details.
:::

```bash
# Set distance between RSEs (lower value = closer), in both directions
rucio rse distance set POSIX_RSE WEBDAV_RSE --distance 1 --bidirectional

# Show it
rucio rse distance show POSIX_RSE WEBDAV_RSE
```

To set a distance in one direction only, leave out `--bidirectional`.

### 2. Protocol Selection

- **Disk RSEs:** Define both `https` and `root` protocols for flexibility
- **Tape RSEs:** Use only `https` protocol to avoid timeout issues
- **Testing:** Use `file://` protocol for local development only

### 3. Prefix Planning

When using the `identity` lfn2pfn algorithm, the scope is appended to the prefix:
- Use generic prefixes like `/storage/rucio` or `/data/experiment`
- Each deployment can use the same prefix with different scopes
- Example: Files with scope `mydata` will be under `/storage/rucio/mydata/`

### 4. Security

- **Certificates:** Keep host certificates up to date
- **Access Control:** Set appropriate account limits
- **SELinux:** Ensure proper context for web-accessible directories

### 5. Monitoring

- Set `storage_usage_tool` for RSE space monitoring
- Configure FTS endpoint for transfer tracking
- Enable logging for protocol operations

### 6. Tape-Specific

- Set reasonable `archive_timeout` values (24 hours recommended). This controls how long FTS waits for file staging to complete
- Use staging-aware clients for file retrieval
- Avoid `root://` protocol for tape systems
- Monitor staging queue length

### 7. Testing

Before deploying to production:
1. Test file upload/download
2. Verify checksum handling
3. Test third-party copy between RSEs
4. Check deletion operations
5. Validate account limits

### 8. Common Pitfalls

- Forgetting to set RSE distances
- Wrong file permissions on WebDAV directories
- Missing SELinux context
- Using `root://` protocol for tape RSEs
- Not setting FTS endpoint for transfers
- Insufficient archive timeout for tape staging

---

## Clean up

Remove what this page created.

```bash
for RSE in POSIX_RSE WEBDAV_RSE EXAMPLE_DISK_RSE EXAMPLE_TAPE_RSE EXPERIMENT_TAPE_RSE; do
  rucio rse remove $RSE
done
rm -r /tmp/$TEST_FILE /tmp/rse-test /tmp/rucio/posix-rse
```

:::note
Removing an RSE only marks it as deleted, and its name stays reserved: adding
an RSE with the same name again fails with `RSE '...' already exists!`. To run
the examples a second time on the same instance, choose new RSE names.
:::

---

## Additional Resources

- [FTS3 Documentation](https://fts3-docs.web.cern.ch/)
- [EOS Documentation](https://eos-docs.web.cern.ch/)
- [CTA Documentation](https://eoscta.docs.cern.ch/)

---

## Quick Reference Commands

Reference syntax: replace the upper-case placeholders. Run
`rucio <command> --help` for all options.

```bash
# List all RSEs
rucio rse list

# Add a new RSE
rucio rse add RSE_NAME

# Add a new protocol (see --help for --port, --impl and --domain-json)
rucio rse protocol add RSE_NAME --hostname HOSTNAME --scheme SCHEME --prefix PREFIX

# Show RSE details
rucio rse show RSE_NAME

# List RSE attributes
rucio rse attribute list RSE_NAME

# Add a new RSE attribute or update an existing one
rucio rse attribute set RSE_NAME --key ATTRIBUTE --value VALUE

# List account limits
rucio account limit list ACCOUNT_NAME

# Modify quota to an account
rucio account limit set ACCOUNT_NAME --rse RSE_NAME --bytes LIMIT

# Test file upload
rucio upload --rse RSE_NAME --scope SCOPE FILE
```
