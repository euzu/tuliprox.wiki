## `config.yml`

An example config file looks like:

```yaml
api: { host: 127.0.0.1, port: 8901, web_root: /home/m3u-filter/web }
threads: 0
working_dir: /home/m3u-filter/data
# sec  min   hour   day of month   month   day of week   year
schedule: "0  0  8,12,16,20,22,1  *  *  *  *"
messaging:
  notify_on:
    - error
    - info
    - stats
  telegram:
    bot_token: '<your telegram bot token>'
    chat_ids:
      - <your telegram chat_id>
video:
  web_search: 'https://www.imdb.com/search/title/?title={}'
  extensions:
    - mkv
    - mp4
    - avi
  download:
    headers:
      User-Agent: "AppleTV/tvOS/9.1.1."
      Accept: "video/*"
    directory: /tmp/
    organize_into_directories: true
    episode_pattern: '.*(?P<episode>[Ss]\d{1,2}(.*?)[Ee]\d{1,2}).*'
templates:
  - name: DE_CHAN
    value: Group ~ "^.DE.*"
  - name: FR_CHAN
    value: Group ~ "^.FR.*"
  - name: ALL_CHAN
    value: >-
      !DE_CHAN! OR
      !FR_CHAN!
sources:
  inputs:
    - enabled: true
      type: xtream
      headers:
        User-Agent: "Mozilla/5.0 (Linux; Tizen 2.3) AppleWebKit/538.1 (KHTML, like Gecko)Version/2.3 TV Safari/538.1"
        Accept: application/json
        Accept-Encoding: gzip
      url: 'http://localhost:8080'
      username: test
      password: test
  targets:
    - name: pl1
      filename: playlist_1.m3u
      type: m3u
      filter: '!ALL_CHAN!'
      options: { ignore_logo: true }
      rename:
        - { field: group, new_name: 1. DE$1, pattern: ^DE(.*) }
      sort:
        groups:
          order: asc
      mapping:
        - France TNT
        - France Premium
        - Belgique
        - Suisse
        - Canada
      watch:
        - 'FR - Movies'
    - name: plxtream
      filename: playlist_1
      type: xtream
      filter: '!FR_CHAN!'
      options: { ignore_logo: true, xtream_skip_live_direct_source: true, , xtream_skip_video_direct_source: true, }
      rename:
        - { field: group, new_name: 1. DE$1, pattern: ^DE(.*) }
      sort:
        groups:
          order: asc
      mapping:
        - France TNT
        - France Premium
        - Belgique
        - Suisse
        - Canada
      watch:
        - 'FR - Movies'
    - filename: playlist_strm
      type: strm
      filter: 'Group ~ "^tv-shows.*"'
      options: { ignore_logo: true, cleanup: true, underscore_whitespace: false, kodi_style: true }
      rename:
        - { field: group, new_name: 1. FR$1, pattern: ^FR(.*) }
      sort:
        groups:
          order: asc

```

### `api`
```yaml
api: {host: localhost, port: 8901, web_root: ./web}
```

`api` contains the `server-mode` settings. To run `m3u-filter` in `server-mode` you need to start it with the `-s`cli argument.  

- `host` is the hostname or ip-address  like `192.168.0.2`  or  `my-server.fr`
- `port` is the port 
- `web_root`is the path which contains the frontend files.

### `threads`
```yaml
threads: 0
```

If you are running on a cpu which has multiple cores, you can set for example `threads: 2` to run two threads.  
Don't use too many threads, you should consider max of `cpu cores * 2`.  
Default is `0`.

> Be aware, if you have multiple sources with the same provider and you use mutiple threads, the provider can block your requests.

### `working_dir`
```yaml
working_dir: ./data
```

`working_dir` is the directory where files are written which are given with relative paths.

The generated files are placed under this directory.

### `schedule`
```yaml
#   sec  min   hour   day of month   month   day of week   year
schedule: "0  0  8,20  *  *  *  *"
```
> This example starts the update every day at 8 AM and 8 PM

Schedule is optional.

At the given times the complete processing is started. Do not start it every second or minute.
You could be banned from your provider. Twice a day should be enough.

### `messaging`
`messaging` is an optional configuration for receiving messages.
Currently only `telegram` is supported.

Messaging is Opt-In, you need to set the `notify_on` message types which are
- `info`
- `stats`
- `error`

```yaml
messaging:
  notify_on:
    - info
    - stats
    - error
  telegram:
    bot_token: '<telegram bot token>'
    chat_ids:
      - '<telegram chat id>'
```

For more information: [Telegram bots](https://core.telegram.org/bots/tutorial)


### `video`
```yaml
video:
  web_search: 'https://www.imdb.com/search/title/?title={}'
  extensions:
    - mkv
    - mp4
    - avi
  download:
    headers:
      User-Agent: "AppleTV/tvOS/9.1.1."
      Accept: "video/*"
    directory: /tmp/
    organize_into_directories: true
    episode_pattern: '.*(?P<episode>[Ss]\\d{1,2}(.*?)[Ee]\\d{1,2}).*'
```

`video` is optional.

* `web_search` is _optional_
example: `https://www.imdb.com/search/title/?title={}`
This is used by the `Web-UI` to search in movie databases.  
It requires:
  - `episode_pattern` to remove episode suffix from titles for searching. 
  - `extensions` to identifiy vod files.

* `extensions` are a list of video file extensions like `mp4`, `avi`, `mkv`.  
This is used for categorizing urls from `M3U` sources and used by the `Web-UI` to provide specific features.  
When you have input `m3u` and output `xtream` the url's with the matching endings will be categorized as `video`.

* `download` is _optional_ and is only necessary if you want to download the video files from the ui 
to a specific directory. if defined, the download button from the `ui` is available.
  - `headers` _optional_, download headers
  - `organize_into_directories` _optional_, orgainize downloads into directories  
  - `episode_pattern` _optional_ if you download episodes, the suffix like `S01.E01` should be removed to place all 
files into one folder. The named capture group `episode` is mandatory.  
Example: `.*(?P<episode>[Ss]\\d{1,2}(.*?)[Ee]\\d{1,2}).*`  
It requires:
  - `episode_pattern` to remove episode suffix from titles when `organize_into_directories` is set `true`. 
  - `extensions` to identifiy vod files.


### `templates`

```yaml
templates:
  - {name: delimiter, value: '[\s_-]*' }
  - {name: quality, value: '(?i)(?P<quality>HD|LQ|4K|UHD)?'}
  - name: DE_CHAN
    value: value: Group ~ "^.DE.*"
  - name: FR_CHAN
    value: Group ~ "^.FR.*"
  - name: ALL_CHAN
    value: >-
      !DE_CHAN! OR
      !FR_CHAN!
```
If you have a lot of repeats in you regexps, you can use `templates` to make your regexps cleaner.
You can reference other templates in templates with `!name!`.

With this definition you can use `delimiter` and `quality` in your regexp's surrounded with `!` like.   `^.*TF1!delimiter!Series?!delimiter!Films?(!delimiter!!quality!)\s*$`  
This will replace all occurrences of `!delimiter!` and `!quality!` in the regexp string.

### 1.5. `sources`
`sources` is a sequence of source definitions, which have two top level entries:
-`inputs`
-`targets`

### 1.5.1 `inputs`
`inputs` is a list of sources.

Each input has the following attributes:

  - `type` is optional, default is `m3u`. Valid values are `m3u` and `xtream`
  - `enabled` is optional, default is true, if you disable the processing is skipped 
  - `persist` is optional, you can skip or leave it blank to avoid persisting the input file. The `{}` in the filename is filled with the current timestamp.
  - `url` for type `m3u` is the download url or a local filename of the input-source. For type `xtream`it is `http://<hostname>:<port>`
  - `epg_url` _optional_ xmltv url
  - `headers` is optional, used only for type `xtream`
  - `username` only mandatory for type `xtream`
  - `pasword`only mandatory for type `xtream`
  - `prefix` is optional, it is applied to the given field with the given value
  - `suffix` is optional, it is applied to the given field with the given value

`persist` should be different for `m3u` and `xtream` types. For `m3u` use full filename like `./playlist_{}.m3u`.
For `xtream` use a prefix like `./playlist_`

`prefix` and `suffix` are appended after all processing is done, but before sort.
They have 2 fields:
  - `field` can be `name` , `group`, `title`
  - `value` a static text

Example input config for `m3u`
```yaml
sources:
- inputs:
    - url: 'test-input.m3u'
      epg_url: 'test-epg.xml'
      enabled: false
      persist: 'playlist_1_{}.m3u'
    - url: 'https://raw.githubusercontent.com/iptv-org/iptv/master/streams/ad.m3u'
    - url: 'https://raw.githubusercontent.com/iptv-org/iptv/master/streams/au.m3u'
    - url: 'https://raw.githubusercontent.com/iptv-org/iptv/master/streams/za.m3u'
  targets:
   - name: test
     output:
       - type: m3u
         filename: test.m3u
```

Example input config for `xtream`
```yaml
sources:
  inputs:
    - type: xtream
      persist: 'playlist_1_1{}.m3u'
      headers:
        User-Agent: "Mozilla/5.0 (Linux; Tizen 2.3) AppleWebKit/538.1 (KHTML, like Gecko)Version/2.3 TV Safari/538.1"
        Accept: application/json
        Accept-Encoding: gzip
      url: 'http://localhost:8080'
      username: test
      password: test
```


### 1.5.2 `targets`
Has the following top level entries:
- `enabled` _optional_ default is `true`, if you disable the processing is skipped
- `name` _optional_ default is `default`, if not default it has to be unique, for running selective targets
- `sort`  _optional_
- `output` _mandatory_ list of output formats
- `processing_order` _optional_ default is `frm`
- `options` _optional_
- `filter` _mandatory_,
- `rename` _optional_
- `mapping` _optional_
- `watch` _optional_

### 1.5.2.1 `sort`
Has three top level attributes
- `match_as_ascii` _optional_ default is `false`
- `groups`
- `channels`

#### `groups` 
has one top level attribute `order` which can be set to `asc`or `desc`.
#### `channels` 
is a list of sort configurations for groups. Each configuration has 3 top level entries.
- `field` can be  `group`, `title`, `name` or `url`.
- `group_pattern` is a regular expression like `'^TR.:\s?(.*)'` which is matched against group title.
- `order` can be `asc` or `desc`

The pattern should be selected taking into account the processing sequence.

```yml
sort:
  groups:
    order: asc
  channels:
    - { field: name,  group_pattern: '^DE.*',  order: asc }
```

### 1.5.2.2 `output`

Is a list of output format:
Each format has 2 properties 
- `type` 
- `filename`

`type` is _mandatory_  for `m3u`, `strm` and `xtream`.  
`filename` is _mandatory_ if type `m3u` or `strm`, otherwise ignored

`strm` output has additional options 
- `underscore_whitespace`
- `cleanup` 
- `kodi_style`.

`xtream` output has additional options 
- `xtream_skip_live_direct_source` 
- `xtream_skip_video_direct_source`

```yaml
output:
  - type: m3u
    filename: {}.m3u
```

### 1.5.2.3 `processing_order`
The processing order (Filter, Rename and Map) can be configured for each target with:
`processing_order: frm` (valid values are: frm, fmr, rfm, rmf, mfr, mrf. default is frm)

### 1.5.2.4 `options`
- ignore_logo `true` or `false` 
- underscore_whitespace `true` or `false`
- cleanup `true` or `false`
- kodi_style `true` or `false`

`underscore_whitespace`, `cleanup` and `kodi_style` are only valid for `strm` output.

- `ingore_log` logo attributes are ignored to avoid caching logo files on devices.
- `underscore_whitespace` replaces all whitespaces with `_` in the path.
- `cleanup` deletes the directory given at `filename`.
- `kodi_style` tries to rename `filename` with [kodi style](https://kodi.wiki/view/Naming_video_files/TV_shows).

### 1.5.2.5 `filter`
The filter is a string with a filter statement.
The filter can have UnaryExpression `NOT`, BinaryExpression `AND OR`, and Comparison `(Group|Title|Name|Url) ~ "regexp"`.
Filter fields are `Group`, `Title`, `Name` and `Url`.
Example filter:  `((Group ~ "^DE.*") AND (NOT Title ~ ".*Shopping.*")) OR (Group ~ "^AU.*")`

If you use characters like `+ | [ ] ( )` in filters don't forget to escape them!!  

The regular expression syntax is similar to Perl-style regular expressions,
but lacks a few features like look around and backreferences.  
To test the regular expression i use [regex101.com](https://regex101.com/).
Don't forget to select `Rust` option which is under the `FLAVOR` section on the left.

### 1.5.2.6 `rename`
Is a List of rename configurations. Each configuration has 3 top level entries.
- `field` can be  `group`, `title`, `name` or `url`.
- `pattern` is a regular expression like `'^TR.:\s?(.*)'`
- `new_name` can contain capture groups variables addressed with `$1`,`$2`,... 

`rename` supports capture groups. Each group can be addressed with `$1`, `$2` .. in the `new_name` attribute.

This could be used for players which do not observe the order and sort themselves.
```yaml
rename:
  - { field: group,  pattern: ^DE(.*),  new_name: 1. DE$1 }
```
In the above example each entry starting with `DE` will be prefixed with `1.`.

(_Please be aware of the processing order. If you first map, you should match the mapped entries!_)

### 1.5.2.7 `mapping`
`mapping: <list of mapping id's>`
The mappings are defined in a file `mapping.yml`. The filename can be given as `-m` argument.

## Example config file
```yaml
threads: 4
working_dir: ./data
api:
  host: localhost
  port: 8901
  web_root: ./web
templates:
- name: PROV1_TR
  value: >-
    Group ~ "(?i)^.TR.*Ulusal.*" OR
    Group ~ "(?i)^.TR.*Dini.*" OR
    Group ~ "(?i)^.TR.*Haber.*" OR
    Group ~ "(?i)^.TR.*Belgesel.*"
- name: PROV1_DE
  value: >-
    Group ~ "^(?i)^.DE.*Nachrichten.*" OR
    Group ~ "^(?i)^.DE.*Freetv.*" OR
    Group ~ "^(?i)^.DE.*Dokumentation.*"
- name: PROV1_FR
  value: >-
    Group ~ "((?i)FR[:|])?(?i)TF1.*" OR
    Group ~ "((?i)FR[:|])?(?i)France.*"
- name: PROV1_ALL
  value:  "!PROV1_TR! OR !PROV1_DE! OR !PROV1_FR!"
sources:
  - inputs:
      - enabled: true
        url: http://myserver.net/playlist.m3u
        persist: ./playlist_{}.m3u
    targets:
      - name: pl1
        output:
          - type: m3u
            filename: playlist_1.m3u
        processing_order: frm
        options:
          ignore_logo: true
        sort:
          order: asc
        filter: "!PROV1_ALL!" 
        rename:
          - field: group
            pattern: ^DE(.*)
            new_name: 1. DE$1
      - name: pl1strm
        enabled: false
        output:
          - type: strm
            filename: playlist_strm
        options:
          ignore_logo: true
          underscore_whitespace: false
          kodi_style: true
          cleanup: true
        sort:
          order: asc
        filter: "!PROV1_ALL!"
        mapping:
           - France
        rename:
          - field: group
            pattern: ^DE(.*)
            new_name: 1. DE$1
```

### 1.5.2.8 `watch`
For each target with a *unique name*, you can define a watched groups.
It is a list of final group names from this target playlist. 
Final means in this case: the name in the resulting playlist after applying all steps
of transformation.

For example given the following configuration:
```yaml
watch:
  - 'FR | Movies'
  - 'FR | Series'
```

Changes from this groups will be printed as info on console and send to 
the configured messaging (f.e. telegram channel).

