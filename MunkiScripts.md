## Install MunkiScripts
### 1. Download
Check out the dropdown and download the .pkg

<img width="250" alt="ScreenShot2" src="https://github.com/SteveKueng/munkiwebadmin/assets/5426904/6d40414f-6728-4ee9-8f7b-defb094874c6">

### 2. Install munkiscripts
Double klick on the .pkg

### 3. Configure munkiscripts
```bash
defaults write /var/root/Library/Preferences/com.github.stevekueng.munkiwebadmin.plist ServerURL -string "http://munkiwebadmin.example.com"
#basic auth key created with: python python -c 'import base64; print "Basic %s" % base64.b64encode("USERNAME:PASSWORD")'
defaults write /var/root/Library/Preferences/com.github.stevekueng.munkiwebadmin.plist authKey -string "QmFzaWMgdGVzdDpwYXNz" 
```
