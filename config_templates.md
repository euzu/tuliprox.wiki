**`templates`**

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

With this definition you can use `delimiter` and `quality` in your regexp's surrounded with `!` like.  
`^.*TF1!delimiter!Series?!delimiter!Films?(!delimiter!!quality!)\s*$`  
This will replace all occurrences of `!delimiter!` and `!quality!` in the regexp string.

