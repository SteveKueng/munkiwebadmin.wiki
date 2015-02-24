## MunkiWeBAdmin

The following settings can be changed in settings.py

### Munki repository and icons Folder
Set the path to your munki repo and your icon folder 

    MUNKI_REPO_DIR = '/Users/Shared/munkirepo'
    ICONS_DIR = 'icons/'

### Git
If your munki repo is a git repository add the path to the git client.
Leave it blank if you don't use git

    GIT_PATH = '/usr/bin/git'

### Warranty lookup
to show warranty information on the detail machine report set it WARRANTY_LOOKUP_ENABLED true

    WARRANTY_LOOKUP_ENABLED = True

### Model lookup
enable MODEL_LOOKUP_ENABLED to show a human readable version of the machines model

    MODEL_LOOKUP_ENABLED = True

### Managed Updates 
display the managed updates key in manifest view

    MANAGED_UPDATES_ENABLED = True

### SSH Button
SSH button in reports detail view for opening an ssh connection. 
Link behind button: ssh://{{ user.username }}@{{ machine.hostname }}

    SSH_BUTTON_ENABLED = True

### VNC Button
VNC button in reports detail view for opening an vnc connection. 
Link behind button: vnc://{{ user.username }}@{{ machine.hostname }}

    VNC_BUTTON_ENABLED = True

### All items
If true all items are shown in manifests autocompletion.

    ALL_ITEMS = True

### Client manifest
Use serial_number or hostname as client manifest. (Manifest behind reports detail view)
Default: serial_number

    CLIENT_MANIFEST = 'hostname'

### Proxy
if MunkiWebAdmin is behind a proxy, and WARRANTY_LOOKUP_ENABLED or MODEL_LOOKUP_ENABLED are enabled, enter the details for the proxy server in the format user:password@example.com:port (user:password@ and :port are optional), otherwise leave blank

    PROXY_ADDRESS = "proxy.example.com:8080"

### Allowed hosts
A list of strings representing the host/domain names that this Django site can serve. This is a security measure to prevent an attacker from poisoning caches and password reset emails with links to malicious hosts by submitting requests with a fake HTTP Host header, which is possible even under many seemingly-safe web server configurations. https://docs.djangoproject.com/en/1.6/ref/settings/#allowed-hosts

    ALLOWED_HOSTS = [
    	'munkiwebadmin.example.com',
    	'webadmin.example.com',
    ]

## Pre-/Postfilght scripts

The following settings can be changed in munkiwebadmin-config