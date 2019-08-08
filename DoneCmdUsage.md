# About DoneCmd

`DoneCmd` is an external program called when a task is finished with environment variables.

```
CLD_DIR=/path/of/DownloadDirectory
CLD_PATH=Torrent-Downloaded-File-OR-Dir
CLD_SIZE=46578901
CLD_TYPE=file
```

* `CLD_DIR` is same with `DownloadDirectory` in the config.
* `CLD_PATH` is the downloaded file path, joining `CLD_DIR` and `CLD_PATH` will be the absolute path to the downloaded file.
* `CLD_SIZE` is the file size in bytes. When `CLD_TYPE=torrent`, is the whole torrent size.
* `CLD_TYPE` is the calling event type, for each torrent task `DoneCmd` will be called at least twice (multiple times if the torrent has more than one file), once with `CLD_TYPE=file` when a file is completed, and `CLD_TYPE=torrent` when the whole torrent completed.
