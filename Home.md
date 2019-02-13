
# Splunk Enterprise Security (ES)

# 1.Instructions
## 1.1 Download and install it
https://www.splunk.com/en_us/download/splunk-enterprise.html#tabs/linux

```
tar -xzvf splunk-7.2.4-8a94541dcfac-Linux-x86_64.tgz
```
## 1.2 Configure 
```
vim splunk/etc/splunk-launch.conf
```
Add this line
```
OPTIMISTIC_ABOUT_FILE_LOCKING = 1
```
## 1.3 Start the daemon
```
sudo ./splunk/bin/splunk start
```
or stop it
```
sudo ./splunk/bin/splunk stop
```
## 1.4 Test from web-interface
```
http://127.0.0.1:8000
```

