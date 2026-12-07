# RobloxLsp — FulSupport

**Version 1.7.0**

RobloxLsp — FulSupport is a full-featured Roblox and Luau language server for VS Code, based on [lua-language-server](https://github.com/sumneko/lua-language-server).

[Original Project](https://github.com/sumneko/lua-language-server) by [sumneko](https://github.com/sumneko)

Make sure you don't have both [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) by sumneko and Roblox LSP enabled.

## Install In VSCode
https://marketplace.visualstudio.com/items?itemName=Nightrains.robloxlsp

## More Info 
https://devforum.roblox.com/t/roblox-lsp-full-intellisense-for-roblox-and-luau/717745

## Get Help

Roblox OS Community Discord Server: https://discord.gg/c4nPcZHwFU

## Alternatives
This extension includes experimental Luau type checking. For the most complete Luau type analysis, use [Luau Language Server](https://marketplace.visualstudio.com/items?itemName=JohnnyMorganz.luau-lsp).

## Version 1.7.0

### Added

- Expanded Luau parsing and syntax support.
- Support for `const` declarations and `const function` syntax highlighting.
- Support for the `vector` primitive and Luau vector library signatures.
- Expanded Roblox and Luau global library definitions.
- Added support for common executor APIs, including buffer, cryptography, filesystem, instance, cache, metatable, thread, input, signal, network, script, clipboard, and WebSocket definitions.
- Scriptable Roblox services are now included in `GetService` completion.
- Improved API update handling with JSON validation and a reload prompt after a successful refresh.

### Improved

- Luau type annotations and aliases.
- Function types and generic type support.
- `continue`, compound assignments, if-expressions, string interpolation, and condition bindings.
- Workspace diagnostics now run without cascading diagnostics through every required file.
- The API refresh process validates downloaded data before replacing bundled files.
- Workspace diagnostic documentation now clearly describes startup, reload, and setting-change behavior.

### Experimental support

- Luau `const` bindings and condition bindings are supported, but condition-binding syntax remains behind experimental feature flags in upstream Luau.
- Experimental Luau type checking is available through the extension settings.

## Features

- Full Roblox Environment
- Full support for [Rojo](https://github.com/Roblox/rojo)
- Built-in support for Roact, Rodux, and TestEz.
- Auto-completion for instances in Roblox Studio
- Auto-updatable API
- Color3 Preview and Picker
- Module Auto-import
- IntelliSense
- Inlay Hints
- Goto Definition
- Find All References
- Hover
- Diagnostics
-  Rename
- Signature Help
- Document Symbols
- Workspace Symbols
- Syntax Check
- Highlight
- Code Action
- Multi Workspace
- Semantic Tokens

## Supported Luau and Roblox areas

- Roblox environment and standard library definitions
- Roblox API classes, properties, events, callbacks, enums, and documented functions
- Luau primitive types, including `vector`
- Luau type annotations, aliases, function types, generic types, and singleton types
- `continue`, compound assignments, if-expressions, and string interpolation
- `const` declarations and condition bindings
- Rojo projects, source maps, and multi-workspace setups
- Roact, Rodux, TestEz, and suggested module imports
- Deprecated member filtering and external library detection
- Roblox Studio plugin server integration
- Scriptable service completion and `GetService` auto-import
- API-Dump and API-Docs auto-update from the Roblox Client Tracker
- Executor/global library definitions for tools that expose Luau APIs

## Supported diagnostics

- Syntax diagnostics
- Luau type-checking diagnostics
- Workspace diagnostics
- Open-file and workspace-level diagnostic modes
- Configurable diagnostic severity and workspace refresh behavior
- Inlay hints for parameter names and variable, return, and assignment types

The parser supports Luau syntax including type annotations and aliases, function types, `continue`, compound assignments, if-expressions, string interpolation, `const` bindings, and condition bindings such as `if local value = expression then` and `while local value = expression do`. Const bindings are immutable and require an initializer. Condition-binding syntax is still behind experimental feature flags in upstream Luau. Global definitions include documented Roblox Luau functions and types, and the bundled Roblox API data is refreshed from Roblox Client Tracker when a newer API version is available. `GetService` completion includes scriptable services from that API data.

### Preview

![avatar](https://i.imgur.com/4sgYDii.gif)
![avatar](https://i.imgur.com/vHbKIJ0.gif)
![avatar](https://cdn.discordapp.com/attachments/434146484758249482/778145929345368064/test.gif)

## Build

You can download the extension with precompiled binaries here: https://github.com/NightrainsRbx/RobloxLsp/releases

If you need to build your own binaries, follow the instructions at https://github.com/sumneko/lua-language-server

## Credit

* [lua-language-server](https://github.com/sumneko/lua-language-server)
* [vscode-luau](https://github.com/Dekkonot/vscode-luau)
* [bee.lua](https://github.com/actboy168/bee.lua)
* [luamake](https://github.com/actboy168/luamake)
* [lni](https://github.com/actboy168/lni)
* [LPegLabel](https://github.com/sqmedeiros/lpeglabel)
* [LuaParser](https://github.com/sumneko/LuaParser)
* [rcedit](https://github.com/electron/rcedit)
* [ScreenToGif](https://github.com/NickeManarin/ScreenToGif)
* [vscode-languageclient](https://github.com/microsoft/vscode-languageserver-node)
* [lua.tmbundle](https://github.com/textmate/lua.tmbundle)
* [EmmyLua](https://emmylua.github.io)
* [lua-glob](https://github.com/sumneko/lua-glob)
* [utility](https://github.com/sumneko/utility)
* [json.lua](https://github.com/actboy168/json.lua)

## Acknowledgement

* [sumneko](https://github.com/sumneko)
* [actboy168](https://github.com/actboy168)
* [Dekkonot](https://github.com/Dekkonot)
* [Dmitry Sannikov](https://github.com/dasannikov)
* [Jayden Charbonneau](https://github.com/Reshiram110)
* [Stjepan Bakrac](https://github.com/z16)
* [Peter Young](https://github.com/young40)
* [Li Xiaobin](https://github.com/Xiaobin0860)
* [Fedora7](https://github.com/Fedora7)
* [Allen Shaw](https://github.com/shuxiao9058)
* [Bartel](https://github.com/Letrab)
* [Ruin0x11](https://github.com/Ruin0x11)
* [uhziel](https://github.com/uhziel)
* [火凌之](https://github.com/PhoenixZeng)
* [CppCXY](https://github.com/CppCXY)
* [Ketho](https://github.com/Ketho)
* [Folke Lemaitre](https://github.com/folke)