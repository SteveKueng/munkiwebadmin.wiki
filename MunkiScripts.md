## Install MunkiScripts
### 1. Download
Check out the dropdown and download the .pkg

![Download scripts screenshot](doc/ScreenShot2.png "")

### 2. Install munkiscripts
Double klick on the .pkg

### 3. Configure munkiscripts
```bash
defaults write /var/root/Library/Preferences/com.github.stevekueng.munkiwebadmin.plist ServerURL -string "http://munkiwebadmin.example.com"
#basic auth key created with: python python -c 'import base64; print "Basic %s" % base64.b64encode("USERNAME:PASSWORD")'
defaults write /var/root/Library/Preferences/com.github.stevekueng.munkiwebadmin.plist authKey -string "QmFzaWMgdGVzdDpwYXNz" 
```
