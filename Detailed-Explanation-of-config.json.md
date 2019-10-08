A sample `json` file will be created on the first run of simple-torrent. 

## Config On the fly

Some of the item can be changed in the WEB UI on the fly, by clicking the first logo from the top right. But items like `DoneCmd` is blocked for security considerations.

![Some of the item can be changed in the WEB UI on the fly](https://user-images.githubusercontent.com/1033514/64501624-b01c2b00-d2f4-11e9-86b4-dc577b85d07a.png)

## Example of `config.json`

```json
{
  "AutoStart": true,
  "EngineDebug": false,
  "MuteEngineLog": true,
  "ObfsPreferred": true,
  "ObfsRequirePreferred": false,
  "DisableTrackers": false,
  "DisableIPv6": false,
  "DownloadDirectory": "/home/ubuntu/Workdir/cloud-torrent/downloads",
  "WatchDirectory": "/home/ubuntu/Workdir/cloud-torrent/torrents",
  "EnableUpload": true,
  "EnableSeeding": true,
  "IncomingPort": 50007,
  "DoneCmd": "",
  "SeedRatio": 1.5,
  "UploadRate": "High",
  "DownloadRate": "Unlimited",
  "TrackerListURL": "https://raw.githubusercontent.com/ngosang/trackerslist/master/trackers_best.txt",
  "AlwaysAddTrackers": true,
  "ProxyURL": ""
}
```

## Explaination of each item

* `AutoStart`: Whether start torrent task on added Magnet/Torrent.
* `EngineDebug`: Print debug log from `anacrolix/torrent` engine (lots of them)
* `MuteEngineLog`: `anacrolix/torrent` engine prints chunks exchanging logs, normal user can just mute them.
* `ObfsPreferred`: Whether torrent header obfuscation is preferred.
* `ObfsRequirePreferred`: Whether the value of `ObfsPreferred` is a strict requirement. This hides torrent traffic from being censored.
* `DisableTrackers`: Don't announce to trackers. This only leaves DHT to discover peers.
* `DisableIPv6`: Don't connect to IPv6 peers.
* `DisableEncryption` A switch disables [BitTorrent protocol encryption](https://en.wikipedia.org/wiki/BitTorrent_protocol_encryption)
* `DownloadDirectory` The directory where downloaded file saves.
* `WatchDirectory` The directory SimpleTorrent will watch and load new added `.torrent`, See [Torrent Watcher](https://github.com/boypt/simple-torrent/wiki/Torrent-Watcher)
* `EnableUpload` Whether send chunks to peers
* `EnableSeeding` Whether upload even after there's nothing further for us. By default uploading is not altruistic, we'll only upload to encourage the peer to reciprocate.
* `IncomingPort` The port SimpleTorrent listens to.
* `DoneCmd` An external program to call on task finished. See [DoneCmd Usage](https://github.com/boypt/simple-torrent/wiki/DoneCmdUsage).
* `SeedRatio` The ratio of task Upload/Download data when reached, the task will be stop.
* `UploadRate`/`DownloadRate` The global speed limiter, a fixed level amoung `Low`(~50k/s), `Medium`(~500k/s) and `High`(~1500k/s) is accepted , `Unlimited` / `0` or empty result in unlimited rate, or a customed value eg: `850k`/`720kb`/`2.85MB`.
* `TrackerListURL`: A https URL to a trackers list, this option is design to retrive public trackers from [ngosang/trackerslist](https://github.com/ngosang/trackerslist). If configred, all trackers will be added to each torrent task.
* `ProxyURL`: Sets usage of Socks5 Proxy. Authentication should be included in the url if needed. Example: `socks5://demo:demo@192.168.99.100:1080`
