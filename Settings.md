# Settings

All settings can be set variably via environment and work for an on direct installation or via docker. 
If further settings are required, the settings.py under app/munkiwebadmin can also be adjusted directly. However, this may result in the app no longer starting.

| Setting      | Description         | Default|
| ------------- |-------------|:------:|
| APPNAME | Django app name | _MunkiWebAdmin_ |
| MUNKI_REPO_DIR | Path to local mounted munkirepo | _/munkirepo_ |
| MAKECATALOGS_PATH | Path. to makecatalogs util | _/munkitools/makecatalogs_ |
| DEFAULT_MANIFEST | shows a default manifest for clients in reports. (serial_number/device_name) | _DEFAULT_MANIFEST_ |
| REPO_MANAGEMENT_ONLY | If true, disables all the report functionality and only uses repo management | _False_ |
| SECRET_KEY | Djange app secret. Set it to something secret for you | _CHANGEME!!!_ |

## Azure Auth
| Setting      | Description         | Default|
| ------------- |-------------|:------:|
| CLIENT_ID | Azure app ID |  |
| CLIENT_SECRET | Azure app secret |  |
| TENANT_ID | Azure tenant ID |  |