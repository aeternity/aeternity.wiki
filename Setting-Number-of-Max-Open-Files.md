# Most Unix Systems

### Check your current limit

```
ulimit -n
> 10000
```

### Use adjusted limits in every session

Create the file `/etc/security/limits.d/epoch.conf` with the following content, but replace the placeholders.

```
<USERNAME_WHICH_IS_RUNNING_EPOCH>  soft nofile <SOFT_LIMIT>
<USERNAME_WHICH_IS_RUNNING_EPOCH>  hard nofile <SOFT_LIMIT>
```

These changes are effective after the next login.

# macOS

### Check your current limit

```
launchctl limit maxfiles
>
>        maxfiles    10000          10000
```

The first number is the soft limit, the second number is the hard limit. Most likely you will need to adjust the soft limit.

### Adjust limit for your current session

```
sudo launchctl limit maxfiles NEW_SOFT_LIMIT NEW_HARD_LIMIT
```

### Use adjusted limits in every session

Create the file `/Library/LaunchDaemons/limit.maxfiles.plist` with the following content, but replace the placeholders.

```
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
   "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>limit.maxfiles</string>
    <key>ProgramArguments</key>
    <array>
      <string>launchctl</string>
      <string>limit</string>
      <string>maxfiles</string>
      <string>SOFT_LIMIT</string>
      <string>HARD_LIMIT</string>
    </array>
    <key>RunAtLoad</key>
    <true />
    <key>ServiceIPC</key>
    <false />
  </dict>
</plist>
```

Change file permission as required for macOS: 

`sudo chown root:wheel /Library/LaunchDaemons/limit.maxfiles.plist`

Then load this configuration file: 

`sudo launchctl load -w /Library/LaunchDaemons/limit.maxfiles.plist`

