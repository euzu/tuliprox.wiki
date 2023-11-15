**`messaging`**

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

