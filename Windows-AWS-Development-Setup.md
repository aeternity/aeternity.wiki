# Start Instance

The AWS instance must be provisioned and started before one can use it. @dincho can perform these actions and provide the connection details.

_NOTE: Only RDP access is needed._

The final connection URL must have this format, but use different IP parts:

```
ec2-18-121-215-148.eu-central-1.compute.amazonaws.com
```

# Connect

You must connect to the AWS instance via RDP using username and password. [@dincho](https://github.com/dincho) can provide these access credentials. You may only connect via RDP using a standard user.

# Set up SSH

In order to have push capabilities in Git you must set up SSH. The safest way to do this is to generate a separate SSH key for accessing the Github repository from the AWS instance.

1. (Optional) Generate new SSH keypair
2. (Optional) Register new SSH public key in your account on Github
3. Share the device containing the folder which contains the SSH keypair in your RDP session. See [a how-to from Microsoft](https://support.microsoft.com/en-ca/help/313292/how-to-gain-access-to-local-files-in-a-remote-desktop-session-to-a-win).
4. Log into the AWS instance
5. Open `Git Bash`
6. Launch `ssh-agent` by executing `eval $(ssh-agent)`
7. Add SSH key to agent by executing `ssh-add //tsclient/PATH/TO/SSH/KEYFILE`

Now you may use SSH and Git as needed in this `Git Bash` window.

# Get or Update Git Repository

When working on the source code it is best you keep the folder somewhere within the user's document directory.

1. Go to documents directory: `cd ${USERPROFILE}/Documents`
2. Clone node source code: `git clone git@github.com:aeternity/aeternity.git`
3. Update an existing repository: `cd aeternity && git fetch origin --prune --tags`

Now work with the source code as needed.

# Prepare msys2

1. Open command prompt
2. Go to source code directory: `cd %USERPROFILE%\Documents\aeternity`
3. Run helper script: `.\scripts\windows\msys2_prepare.bat`

This procedure should be repeated every once in a while to keep the installation up-to-date.

# Work with the node source code

1. Open command prompt
2. Go to source code directory: `cd %USERPROFILE%\Documents\aeternity`
3. Run helper script: `.\scripts\windows\msys2_shell.bat`

This opens a new `bash` window which can be used for working with the source code within `msys2`. This means `make` targets can be used as on `Linux`.

First go to source code directory: `cd ${USERPROFILE}/Documents/aeternity`

## Examples

Compile: `make`

Generate Package: `make package`

# Testing a Release Package

1. Get the `.zip` file and unpack it into a new directory, which we'll call `RELEASE_DIR` here
2. Copy the following file contents into `%RELEASE_DIR%\aeternity.yaml`:

```
chain:
    persist: true
    db_path: ..\Documents\aeternity_chain_data
```

This will ensure that the data is persisted in a separate directory, which can be re-used for later tests and new releases.

3. Start the node by double-clicking the file `aeternity.exe` in the `RELEASE_DIR` and follow the sync progress
4. Open a `Git Bash` window
5. Call the API and inspect the output: `curl http://127.0.0.1:3013/v2/blocks/top`