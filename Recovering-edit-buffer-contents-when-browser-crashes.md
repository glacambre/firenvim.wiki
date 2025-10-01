When you edit a field with Firenvim, it creates a temporary file for Neovim to use. That file name is guaranteed unique. So, if your browser (or Neovim) crashes after you've entered 100's of lines of text (that long email), you might want to recover what you can. The good news is that Neovim is very good about saving data, so that even with a computer crash, you may not have lost much. But the Firenvim workflow for recovery is a bit different.

1. Find the directory for the files Firenvim created for the text field. The location of this directory will vary by OS:
    - For Windows, it is in the `env:LocalAppData\Temp\firenvim` directory.
    - On Linux/Mac, it is in `$XDG_RUNTIME_DIR/firenvim` or `$TMPDIR/firenvim` or `/tmp/firenvim`.
2. In that directory, find the appropriate file. There will only be files there for active Firenvim sessions (or crashed sessions). They all start with the host name of the web page they originate from.
3. Recover the file in the [normal way](https://neovim.io/doc/user/recover.html#recovery), then save a copy of the file somewhere else. E.g. `:write ~/Downloads/recovered-text.txt` will work on most systems
4. Go back to your browser, and activate Firenvim on the same text area where the crash occurred. Likely, the contents will only be as current as when you started the last pre-crash session.
5. Read in the recovered contents you saved above (e.g. `:read ~/Downloads/recovered-text.txt`), merge if needed, and continue normally.