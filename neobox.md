This command has adapoted all features from [NeoBox](https://github.com/moqsien/neobox).

NeoBox is a Free VPN Client.

For more information, **see** [NeoBox wiki](https://github.com/moqsien/neobox/wiki).

```bash
moqsien@moqsiendeiMac ~ % g nb -h
NeoBox related CLIs.

Usage:
   neobox [command]

Aliases:
  neobox, nb

Available Commands:
  autostart     This command is for auto-start on system booting.
  dowload-confs Downloads config files from remote repo.
  gen-script    Generates an autostart script for NeoBox.
  keeper        Start NeoBox keeper.
  runner        Start NeoBox server.
  shell         Start NeoBox shell.
  upload-confs  Uploads config files to remote repo.

Flags:
  -h, --help   help for neobox

Use " neobox [command] --help" for more information about a command.
```

- Subcommands **"dowload-confs"** and **"upload-confs"** will help you to backup your neobox resources.

- **Note** that, you only need to take care of subcommand **"shell"** which will help you start/stop NeoBox.

- **"gen-script"** will generate a shell script or batch file, then you can add the generated file to your **Login Items**.
