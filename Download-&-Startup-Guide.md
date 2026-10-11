## Downloading: Linux & macOS
Ensure you have GitHub CLI to install the app cleanly into your home directory. If you do not have it installed, simply type `gh` and follow the prompts on the screen to accept the installation. Following that, paste the download command to pull the current latest app binaries:
```bash
gh repo clone va-desai-dev/ENGRAISERVER
```

## Quickstart: Linux & macOS
Once you have downloaded the application folder, simply run the following to initiate the first-launch:
```bash
engrai-server init   # first-time setup
engrai-server serve #launches the app
```
The `engrai-server init` is only required for the first-time setup. Subsequent launches just require `engrai-server serve` command. 
**Important Note:** The quickstart launch requires the Terminal session to be running. You can quit the session by closing terminal app window or pressing <kbd>Ctrl</kbd> + <kbd>C</kbd> (or <kbd>q</kbd>).

## Always Running Background Service: Linux ONLY
If you wish to serve the app as a system-service in the background for Linux kernels such as server-operating systems etc, you will need to paste the following commands to set it up. $USER needs to be replaced with your username for your Linux login: 
```bash
engrai-server service install --now
loginctl enable-linger "$USER"
```
Reference the quick controls for managing, stopping, restarting and checking the status of engrai-server when running in the background:

| Usage | Command |
|-------|---------|
| Checking Status | `engrai-server service status` |
| Restarting or Relaunching | `engrai-server service restart` |
| Stopping | `engrai-server service stop` |
| Requesting Usage Log | `journalctl --user -u engrai-server -f` |