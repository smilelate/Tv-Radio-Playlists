# Tv-Radio 云清单 / Cloud Playlists

Tv-Radio Android 应用的公开 M3U 云清单仓库。应用联网启动时会自动拉取以下清单并缓存到本地；离线时继续使用上次缓存 + 本地导入清单。

## 文件

- Tv.m3u：电视频道清单（292 条）
- Radio.m3u：广播电台清单（670 条）

## 应用内使用的云清单地址（按顺序自动回退）

### 电视 TV
- https://raw.githubusercontent.com/smilelate/Tv-Radio-Playlists/main/Tv.m3u
- https://cdn.jsdelivr.net/gh/smilelate/Tv-Radio-Playlists@main/Tv.m3u
- https://fastly.jsdelivr.net/gh/smilelate/Tv-Radio-Playlists@main/Tv.m3u

### 电台 RADIO
- https://raw.githubusercontent.com/smilelate/Tv-Radio-Playlists/main/Radio.m3u
- https://cdn.jsdelivr.net/gh/smilelate/Tv-Radio-Playlists@main/Radio.m3u
- https://fastly.jsdelivr.net/gh/smilelate/Tv-Radio-Playlists@main/Radio.m3u

## 合并规则

1. 最终清单 = 内置默认频道 + 本地自定义/导入清单 + 云清单快照。
2. 相同流地址（URL）只保留一条，本地清单优先。
3. 栏目名称相同但流地址不同：后出现的频道自动在名称后追加编号（如 `河北卫视 2`、`河北卫视 3`）。
4. 云清单拉取失败不影响使用：保留最近一次成功的本地快照。
5. 应用对电视、电台云清单各自最多成功拉取 2 次，达到 2 次后永久停止自动拉取。
6. 最近一次成功拉取满 23.5 小时后提醒导入本地频道清单；未取消时每 10 分钟提醒一次，点击「取消提醒」后本次快照不再显示，下次云清单更新后重新启用。