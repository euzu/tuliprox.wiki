# 1. m3u-filter

Some of the `m3u-filter` features are:
- `filter`, `raname`, `map` entries of playlists with `regular-expressions`
- mimick `XTREAM`-Server or a `M3U`-Server with api-endpoints
- create files for `Kodi`
- process *one*/*multiple* source(s) and produce *one*/*multiple* playlist(s)
- use templates for filter to avoid repetitions
- define filter as statements
- schedule updates
- send telegram bot messages 
- watch changes in groups and get messages


`m3u-filter` needs configurations for doing its job.
There are three configuration files in yaml format.
- config.yml
- mapping.yml
- api-proxy.yml

## 1.1. config.yml
Is mandatory to run `m3u-filter`.  
Detailled explanation is [[here|config]].

## 1.1. mapping.yml
Is optional and used for advanced mapping functionality.  
Detailled explanation is [[here|mapping]].

# 1.1. api-proxy.yml
Is optional and used for api-endpoints for xtream and m3u server mimiking.  
Detailled explanation is [[here|api-proxy]].


## 1.1. Other Topics
- [[Program Arguments|program_arguments]]
- [[Logging|logging]]
- [[Compilation|compilation]]
- [[Docker|docker]]
