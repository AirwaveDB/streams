# AirwaveDB Streams

[Open the radio browser](https://airwavedb.riyo.me/) · **[Browse country playlists and JSON](https://github.com/AirwaveDB/.github/blob/main/COUNTRIES.md)** · [Get stream URLs in code](https://github.com/AirwaveDB/api#get-stream-urls) · [Latest stream index](https://raw.githubusercontent.com/AirwaveDB/streams/main/data/index.json)

Copy a playlist link into your player's **Open Network Stream** dialog: [Japan](https://raw.githubusercontent.com/AirwaveDB/streams/main/streams/jp.m3u) · [Germany](https://raw.githubusercontent.com/AirwaveDB/streams/main/streams/de.m3u) · [United States](https://raw.githubusercontent.com/AirwaveDB/streams/main/streams/us.m3u).

For one station, open [Japan's stream records](https://raw.githubusercontent.com/AirwaveDB/streams/main/data/streams/JP.json), find the name and copy the full `url`, including any query parameters. Use the URL rather than a resolved IP address: the host, path and query can all matter.

## Data

- `data/streams/<CC>.json` — stream metadata split by ISO 3166-1 alpha-2 country code
- `streams/<cc>.m3u` — country playlists
- `data/index.json` — stream counts, source database snapshot, identity strategy, quality counters, and country index

## Stream schema

The canonical machine-readable schema is [`schema/stream.schema.json`](schema/stream.schema.json), using JSON Schema 2020-12.

```json
{
  "id": "aws_ff0d260f65138a051d9e",
  "stationId": "awb_c89923852f31a58c4a4c",
  "name": "Example Radio",
  "country": "JP",
  "url": "https://example.com/live.mp3",
  "codec": "mp3",
  "bitrate": 128,
  "protocol": "https",
  "hls": false,
  "sources": ["radio-browser"],
  "sourceIds": ["source-record-id"],
  "lastCheckOk": true,
  "lastCheckedAt": "2026-10-13T00:00:00Z"
}
```

`sources` and `sourceIds` are provenance sets. They record which upstream datasets and upstream identifiers contributed to the endpoint; their array positions are not a source-to-ID mapping contract.

Stream IDs are stabilized from upstream provenance and the previous canonical snapshot. A broadcaster can rotate or sign its playback URL without forcing a new AirwaveDB stream ID when the upstream stream identity is still known. If a previously merged endpoint later splits into multiple endpoints, one branch keeps the old ID and the others receive new deterministic IDs so IDs remain unique.

A stream's `stationId` points to a [station](https://github.com/AirwaveDB/database). `bitrate` is in kbps; `0` means unknown. A missing codec is `null`. Streams marked `hls: true` need a compatible player. If an endpoint fails, try another stream for that station.

`lastCheckOk` and `lastCheckedAt` reflect upstream information, not the [independent checker's](https://github.com/AirwaveDB/checker) reports. AirwaveDB does not host or proxy streams. Availability can change at any time.

## Playlists

Choose a code in the [country list](https://github.com/AirwaveDB/.github/blob/main/COUNTRIES.md). Playlist filenames use lowercase (`jp.m3u`); source JSON filenames use uppercase (`JP.json`). To save a playlist instead of opening it:

```sh
curl -fsSL https://raw.githubusercontent.com/AirwaveDB/streams/main/streams/jp.m3u -o jp.m3u
```

Each M3U entry includes `station-id`, `stream-id`, codec and bitrate attributes followed by the stream URL. One station can have multiple entries. Refresh the playlist if URLs expire.

## Public API

[AirwaveDB/api](https://github.com/AirwaveDB/api#public-files) joins stations and their endpoints. For example, [Japan](https://raw.githubusercontent.com/AirwaveDB/api/main/v1/countries/jp.json) lists stations by location, while [Japanese](https://raw.githubusercontent.com/AirwaveDB/api/main/v1/languages/ja.json) selects by language. These snapshots can update after the playlists.

## Sources

The automated import uses [Radio Browser and verified-radio-streams](https://github.com/AirwaveDB/database/blob/main/SOURCES.md). Source records are matched through `AirwaveDB/database/data/source_map.json`, keeping station identity separate from stream identity.

## Updates

Streams are rebuilt automatically after the database update window. `data/index.json` records the exact `databaseGeneratedAt` snapshot used by the build so downstream API builds can reject mismatched database/stream generations. A large unexpected reduction is rejected instead of replacing a healthy snapshot with incomplete upstream data.

## License

AirwaveDB's directory data is released under [CC0 1.0](LICENSE). Stream URLs and broadcasts are controlled by their respective operators and rights holders.
