# m3u-filter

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
There are three configuration files in yaml format.
- [[config.yml|config]]  is mandatory to run `m3u-filter`
- [[mapping.yml|mapping]]  is optional and used for advanced mapping functionality
- [[api-proxy.yml|api-proxy]] is optional and used for api-endpoints for xtream and m3u server mimiking


## Other Topics
- [[Program Arguments|program_arguments]]
- [[Logging|logging]]
- [[Compilation|compilation]]
- [[Docker|docker]]
