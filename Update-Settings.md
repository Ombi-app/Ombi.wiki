### Use Script

You can use your own update script here, please note that this will have to manage the termination and start of the Ombi process. You will have to terminate Ombi yourself.

### Script Path

The path to your script, we will automatically pass it the following arguments in the following order:

```
YourScript {UpdateDownloadUrl} {CurrentOmbiProcessId} {CurrentInstallLocation} {ProcessName} {Ombi Host Argument} {Ombi StoragePath Argument}
```

The `{UpdateDownloadUrl}` is the Download that will contain either the .zip or .tar.gz file.