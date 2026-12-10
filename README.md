# Watermelonabc's LazyIDA

Make your IDA Lazy!

This fork merges functionality from [P4nda0s’ fork](https://github.com/P4nda0s/LazyIDA) and implements some improvements.

Have quickly tested on **IDA Pro 9.5.261026**.

May have bugs because I'm not a pretty good programmer. Please report bug to **me**!

> [!NOTE]
>
> As [the upstream](https://github.com/L4ys/LazyIDA) mentioned, many features of the plugin are now outdated or built-in.
>
> But it and its forks do have some QoL functions that I want. On the other hand, when I learned IDA as a fresher, a lecturer recommanded this plugin and I use it from then on.
> 
> ~~So I try to maintain this project for myself.~~ With the assistance of AI, it would be easier to maintain the plugin.
>
> I may adapt some functions to [HappyIDA](https://github.com/HappyIDA/HappyIDA) because "it has a better code architecture for adding new features". I'm thinking :)

## Installation

The latest internal version of the plugin is `1.2.0`.

1. Clone this repository into your IDA plugins directory. Usually it's:

- Windows: `%APPDATA%\Hex-Rays\IDA Pro\plugins\`
- macOS/Linux: `~/.idapro/plugins/`

2. Restart IDA.
3. If you find `LazyIDA ({PLUGIN_VERSION}) by Watermelonabc has been loaded.` in Output window, you are all set :)

> [!NOTE]
> Information in `ida-plugin.json` will not be updated. I'm not familiar to IDA plugin development and I don't want to affect the upstream project.

## Features

- Functions from [P4nda0s’ fork](https://github.com/P4nda0s/LazyIDA)

    - Jump to other based-address without rebase the idb.

      shortcuts: Shift + G, LazyIDA will copy the address from clipboard, and fill it in 'Target Addr'.

    - lazy dumper, A tool for dump memory to a file, you can specify it size in ui. (No need for script when unpacking)
    - paste data to arbitary address, supports paste from HEX, BASE64, or ASCII
    - Copy RVA (Relative Virtual Address)

- I removed "Remove function return type in Hex-Rays" because IDA 7.5+ has this feature built-in.

- Convert data into different formats, output will also be automatically copied to the clipboard:

![2016-06-12 11 01 57](https://cloud.githubusercontent.com/assets/5360374/15991854/b813070a-30f1-11e6-931e-08ae85355cca.png)
![2016-06-12 11 03 18](https://cloud.githubusercontent.com/assets/5360374/15991863/e5271146-30f1-11e6-89ac-bafd46eb1e45.png)

- Scan for format string vulnerabilities using Hex-rays API:

![2016-06-15 8 19 03](https://cloud.githubusercontent.com/assets/5360374/16064234/da39aa8c-32d1-11e6-89b8-1709cef270f5.png)
- Jump to vtable functions by double-clicking
- Lazy shortcuts:
  - Disasm Window: 
    - `w`: Copy address of current line into clipboard
  - Hex-rays Window: 
    - `w`: Copy address of current item into clipboard
    - `c`: Copy name of current item into clipboard

## License

LazyIDA is licensed under [MIT license](https://mit-license.org/). See [LICENSE](LICENSE) for detail.

Copyright (c) 2016 Lays

Copyright (c) 2020 P4nda0s

Copyright (c) 2026 rt265
