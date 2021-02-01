# About DoneCmd

`DoneCmd` is an external program called when a task is finished. The program must be executable (eg: mode `0755`).

`DoneCmdThreshold: "30s"`

DoneCmdThreshold is a time duration since the task started. `DoneCmd` will not be called if the task is finished within this duration. This prevents files already in the download directory but a task is re-added to download the same file, calling the `DoneCmd` too soon. If you have a fast internet connection that a task takes only few seconds, set to `"0"` to disable this feature.

When `DoneCmd` is called, the following environment variables are set:
```
CLD_DIR=/path/of/DownloadDirectory
CLD_PATH=Torrent-Downloaded-File-OR-Dir
CLD_SIZE=46578901
CLD_TYPE=file
CLD_HASH=12345678901234567890abcdefgabcdefg
CLD_RESTAPI=127.0.0.1:2001
```

* `CLD_DIR` is same with `DownloadDirectory` in the config.
* `CLD_PATH` is the downloaded file path, joining `CLD_DIR` and `CLD_PATH` will be the absolute path to the downloaded file.
* `CLD_SIZE` is the file size in bytes. When `CLD_TYPE=torrent`, is the whole torrent size.
* `CLD_TYPE` is the calling event type, for each torrent task `DoneCmd` will be called at least twice (multiple times if the torrent has more than one file), once with `CLD_TYPE=file` when a file is completed, and `CLD_TYPE=torrent` when the whole torrent completed.
* `CLD_HASH` is the hash of the torrent.
* `CLD_RESTAPI` is the `--rest-api` argument of the program.

An example of bash script using this env varilables to do useful things, is provided under [scripts/doneCMD.sh](/boypt/simple-torrent/blob/master/scripts/doneCMD.sh)

# Trouble Shooting

SimpleTorrent logs details when running `DoneCmd`, heres example output from `journalctl`:

```
Aug 19 16:41:41 host.net cloud-torrent[8522]: [DoneCmd] [/usr/local/bin/add2aria2.py] environ:[LANG=en_US.utf8 PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin HOME=/var/lib/nginx LOGNAME=nginx USER=nginx SHELL=/sbin/nologin CLD_DIR=/srv/http/dl/cloud CLD_PATH=魔道祖师 羡云篇 01.mp4 CLD_SIZE=324558998 CLD_TYPE=file]
Aug 19 16:41:42 host.net cloud-torrent[8522]: [DoneCmd] Output: ID:[256] AddURL: xxxx----.mp4
```

The first line is the external program and it's starting environment virables, other than those starts with `CLD_`, they are derived from SimpleTorrent.

The second line is the stdout/stderr output combined from the external program.

If there were errors running the program, the message also logged here.

Note that there maybe spaces in the variable `CLD_PATH`, when the program is an shell script, remember to double quote it: `echo "$CLD_PATH"`