This command will backup your browser-related files to remote repo after **encrypted** by zip.

The related files would be bookmark-list, password-list, extension-list.

```bash
moqsien@moqsiendeiMac ~ % g b -h
Manages data for different browsers.

Usage:
   browser [command]

Aliases:
  browser, b

Available Commands:
  download    Downloads browser data from remote repo.
  list        Lists the supported browsers and dir to save your data.
  upload      Uploads your browser data to remote repo.

Flags:
  -h, --help   help for browser

Use " browser [command] --help" for more information about a command.
```

Use **"g b u your-browser-name"** to upload files for a certain browser.

**Note**: Go [config](https://github.com/moqsien/gvc/wiki/config) to see how to configure a remote repository.

```bash
moqsien@moqsiendeiMac ~ % g b u -h
Example: b u <browser_name: To see browser name list, please use command "b list">.

Usage:
   browser upload [flags]

Aliases:
  upload, u

Flags:
  -h, --help   help for upload
```

See supported browsers.

```bash
moqsien@moqsiendeiMac ~ % g b l
brave  chrome  chrome-beta  chromium  coccoc  edge  firefox  opera  opera-gx  vivaldi  yandex
```
