# **DEPRECATED**
# **Wiki is currently behind the README.md**

![m3ufilter-logo](https://github.com/user-attachments/assets/8ef9ea79-62ff-4298-978f-22326c5c3d02)


Some of the `m3u-filter` features are:
- `filter`, `raname`, `map` entries of playlists with `regular-expressions`
- mimik `XTREAM`-Server or a `M3U`-Server with api-endpoints
- create files for `Kodi`
- process *one*/*multiple* source(s) and produce *one*/*multiple* playlist(s)
- use templates for filter to avoid repetitions
- define filter as statements
- schedule updates
- send telegram bot messages 
- watch changes in groups and get messages


`m3u-filter` needs configurations for doing its job.
There are four configuration files in yaml format.
- [[config.yml|config]]  is mandatory to run `m3u-filter`
- [[source.yml|sources]]  is mandatory to run `m3u-filter`
- [[mapping.yml|mapping]]  is optional and used for advanced mapping functionality
- [[api-proxy.yml|api-proxy]] is optional and used for api-endpoints for xtream and m3u server mimiking


## Use Cases
- [[m3u provider|scenario_m3u_provider]]
- [[xtream provider|scenario_xtream_provider]]
- [[enhanced mapping]]

## Other Topics
- [[Program Arguments|program_arguments]]
- [[Logging|logging]]
- [[Compilation|compilation]]
- [[Docker|docker]]
- [[Alpine Linux LXC Container|alpinelxc]]


## Overview

`m3u-filter`can merge multiple inputs to multiple output formats

![m3u-filter-overview](https://github.com/euzu/m3u-filter/assets/33094714/9a3449ac-c646-4bb4-a5ab-320a588d35c8)