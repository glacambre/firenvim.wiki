This is a collection of websites or buffers where firenvim is either useless or broken.
It directly uses the localSettings format for convenient copying.

```vim
    \ 'localSettings': {
        \ '.*': {
            \ 'cmdline': 'firenvim',
            \ 'priority': 0,
            \ 'selector': 'textarea:not([readonly]):not([class="handsontableInput"]), div[role="textbox"]',
            \ 'takeover': 'always',
        \ },
        \ '.*notion\.so.*': { 'priority': 9, 'takeover': 'never', },
        \ '.*docs\.google\.com.*': { 'priority': 9, 'takeover': 'never', },
        \ '.*openstreetmap\.org.*': { 'priority': 9, 'takeover': 'never', },
    \ }
```

## Notes

- Dokuwiki creates a div with the class `handsontableInput` when you edit a cell in a table
- OSM: https://github.com/glacambre/firenvim/issues/607
- Google Docs: https://github.com/glacambre/firenvim/issues/630