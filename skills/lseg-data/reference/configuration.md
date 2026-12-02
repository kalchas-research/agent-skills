# Configuration and sessions

Source baseline: official [`Configuration/lseg-data.config.json`](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/blob/lseg-data-examples/Configuration/lseg-data.config.json) and [`EX-4.01.01-Sessions.ipynb`](https://github.com/LSEG-API-Samples/Example.DataLibrary.Python/blob/lseg-data-examples/Examples/4-Session/EX-4.01.01-Sessions.ipynb).

## Choose the session

| Need | Session |
|---|---|
| Python runs on the same machine as LSEG Workspace or CodeBook | Desktop (`desktop.workspace`) |
| Direct cloud access with User/Machine ID (OAuth2 v1 Password Grant) | Platform (`platform.ldp`) |
| Direct cloud or RTO access with Service ID (OAuth2 v2 Client Credentials) | Platform (`platform.ldpv2`) |
| Streaming from an on-prem Real-Time Distribution System (RTDS) | Platform (`platform.deployed`) |
| Local streaming plus cloud non-streaming | Platform with deployed-system settings and an LDP grant |

Desktop requires LSEG Workspace running locally (Eikon Desktop was withdrawn on 30 June 2025, and the legacy `refinitiv.data.eikon` module was removed in `lseg-data` 2.0). Platform requires separately licensed credentials; V1 Password Grant requires an app key, whereas V2 Client Credentials uses `client_id` (Service ID) and `client_secret`. Entitlements still govern accessible content, and Workspace and Platform accounts often carry different permissions.

Install `lseg-data` in an isolated virtual environment (`lseg-data` 2.1.1 constrains `Python >=3.9`, `pandas >=2.0, <3.0`, `httpx <0.28`, `httpcore <1.1.0`).

## Config file

The library looks for `lseg-data.config.json` beside the script/notebook, in the user folder, or under `LD_LIB_CONFIG_PATH` (and supports `LDPLIB_ENV_DIR` for environment-specific config). The v1 names `refinitiv-data.config.json`, `RD_LIB_CONFIG_PATH`, and `RDPLIB_ENV_DIR` were replaced in v2.0:

```python
import os

os.environ["LD_LIB_CONFIG_PATH"] = "/path/to/config-directory"
```

Config shape covering V1, V2, deployed, and desktop sessions:

```json
{
  "logs": {
    "level": "info",
    "transports": {
      "console": {"enabled": true},
      "file": {"enabled": false, "name": "lseg-data-lib.log"}
    }
  },
  "sessions": {
    "default": "platform.ldp",
    "platform": {
      "ldp": {
        "app-key": "APP_KEY",
        "username": "LDP_LOGIN_OR_MACHINE_ID",
        "password": "LDP_PASSWORD",
        "signon_control": true
      },
      "ldpv2": {
        "client_id": "SERVICE_ID",
        "client_secret": "CLIENT_SECRET",
        "signon_control": true,
        "app-key": ""
      },
      "deployed": {
        "app-key": "APP_KEY",
        "realtime-distribution-system": {
          "url": "HOST:PORT",
          "dacs": {
            "username": "DACS_ID",
            "application-id": 256,
            "position": ""
          }
        }
      }
    },
    "desktop": {
      "workspace": {"app-key": "APP_KEY"}
    }
  }
}
```

Do not commit populated values. If using `${ENV_VAR}` placeholders, verify that the installed library/config loader expands them; otherwise resolve them in application code or construct the session programmatically.

In `lseg-data` 2.0+, Platform `signon_control` defaults to `false` (maps to `takeExclusiveSignOnControl`). Set `"signon_control": true` explicitly if you want a new sign-in to supersede an existing session and reduce `"Session quota is reached"` errors.

## Access-layer lifecycle

```python
import lseg.data as ld

ld.open_session()                         # configured default
ld.close_session()

desktop = ld.open_session("desktop.workspace")
desktop.close()

custom = ld.open_session(config_name="/path/to/lseg-data.custom.config.json")
custom.close()
```

The most recently opened session becomes the default. Close non-default sessions explicitly.

## Session-layer lifecycle

Create from config:

```python
import lseg.data as ld

session = ld.session.Definition().get_session()
desktop = ld.session.desktop.Definition("workspace").get_session()
platform = ld.session.platform.Definition("ldp").get_session()
by_full_name = ld.session.Definition("desktop.workspace").get_session()

ld.session.set_default(session)
assert ld.session.get_default() is session

session.open()
state = session.open_state
session.close()
```

Create a desktop session without config:

```python
session = ld.session.desktop.Definition(app_key=app_key).get_session()
```

Create a direct platform session (OAuth2 v1 Password Grant):

```python
session = ld.session.platform.Definition(
    app_key=app_key,
    grant=ld.session.platform.GrantPassword(
        username=username,
        password=password,
    ),
    signon_control=True,
).get_session()
```

Create a direct platform session (OAuth2 v2 Client Credentials):

```python
session = ld.session.platform.Definition(
    app_key=app_key,  # optional/placeholder for V2 when not required by endpoint
    grant=ld.session.platform.ClientCredentials(
        client_id=client_id,
        client_secret=client_secret,
    ),
    signon_control=True,
).get_session()
```

Create an on-prem streaming session:

```python
session = ld.session.platform.Definition(
    app_key=app_key,
    deployed_platform_host=host,
    deployed_platform_username=dacs_username,
).get_session()
```

Supplying both `grant` and deployed-platform settings routes streaming through the deployed system and non-streaming requests through LDP.

## Datagrid and service config knobs

Runtime config can be inspected or adjusted via `ld.get_config()` or `session.config.set_param(...)`:

- `apis.data.datagrid.use_streaming_for_pricing_fields` (added in v2.0): controls whether pricing fields in `get_data` use streaming or the DataGrid source.
- `apis.data.datagrid.underlying-platform`: Desktop sessions default to `"udf"` (legacy `DataGrid_StandardAsync`, where async ticket polls can count toward rate limits); Platform sessions automatically use `"rdp"` and ignore `"udf"`. Switching Desktop to `"rdp"` avoids UDF ticket polling and relies on `http.request-timeout`, but LSEG support has noted multi-date row alignment differences (for example on dividend dates with `SDate`/`EDate`), so verify output alignment when overriding.
- `http.request-timeout`: controls HTTP request timeout in seconds.

## Operational checks

1. Confirm the installed package version and virtual environment dependencies.
2. Confirm the selected session name and config path without logging secrets.
3. For desktop mode, confirm LSEG Workspace is running under the entitled user.
4. Open the session once and inspect `open_state`.
5. Run one minimal, entitled request.
6. Close the session in `finally` or application shutdown.

## Failure triage

| Symptom | Check |
|---|---|
| Config not found | Filename (`lseg-data.config.json`), working directory, user directory, `LD_LIB_CONFIG_PATH`, `LDPLIB_ENV_DIR` |
| Desktop connection fails | LSEG Workspace running locally, app key, proxy availability |
| Platform authentication fails | License, V1 username/password/app key vs V2 `client_id`/`client_secret`, sign-on policy |
| `"Session quota is reached"` | Concurrent sessions open; close unused sessions or set `signon_control=True` |
| `403` | Product entitlement or Workspace API proxy permission |
| Streaming works but snapshots fail | Deployed-only session lacks an LDP grant |
| Wrong session used | Last-opened/default session and explicit session arguments |

Do not retry authentication, permission, entitlement, or invalid-config failures.
