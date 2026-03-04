myls
=================

A new CLI generated with oclif


[![oclif](https://img.shields.io/badge/cli-oclif-brightgreen.svg)](https://oclif.io)
[![Version](https://img.shields.io/npm/v/myls.svg)](https://npmjs.org/package/myls)
[![Downloads/week](https://img.shields.io/npm/dw/myls.svg)](https://npmjs.org/package/myls)


<!-- toc -->
* [Usage](#usage)
* [Commands](#commands)
<!-- tocstop -->
# Usage
<!-- usage -->
```sh-session
$ npm install -g myls
$ myls COMMAND
running command...
$ myls (--version)
myls/0.0.0 darwin-arm64 node-v22.19.0
$ myls --help [COMMAND]
USAGE
  $ myls COMMAND
...
```
<!-- usagestop -->
# Commands
<!-- commands -->
* [`myls hello PERSON`](#myls-hello-person)
* [`myls hello world`](#myls-hello-world)
* [`myls help [COMMAND]`](#myls-help-command)
* [`myls plugins`](#myls-plugins)
* [`myls plugins add PLUGIN`](#myls-plugins-add-plugin)
* [`myls plugins:inspect PLUGIN...`](#myls-pluginsinspect-plugin)
* [`myls plugins install PLUGIN`](#myls-plugins-install-plugin)
* [`myls plugins link PATH`](#myls-plugins-link-path)
* [`myls plugins remove [PLUGIN]`](#myls-plugins-remove-plugin)
* [`myls plugins reset`](#myls-plugins-reset)
* [`myls plugins uninstall [PLUGIN]`](#myls-plugins-uninstall-plugin)
* [`myls plugins unlink [PLUGIN]`](#myls-plugins-unlink-plugin)
* [`myls plugins update`](#myls-plugins-update)

## `myls hello PERSON`

Say hello

```
USAGE
  $ myls hello PERSON -f <value>

ARGUMENTS
  PERSON  Person to say hello to

FLAGS
  -f, --from=<value>  (required) Who is saying hello

DESCRIPTION
  Say hello

EXAMPLES
  $ myls hello friend --from oclif
  hello friend from oclif! (./src/commands/hello/index.ts)
```

_See code: [src/commands/hello/index.ts](https://github.com/wepie/myls/blob/v0.0.0/src/commands/hello/index.ts)_

## `myls hello world`

Say hello world

```
USAGE
  $ myls hello world

DESCRIPTION
  Say hello world

EXAMPLES
  $ myls hello world
  hello world! (./src/commands/hello/world.ts)
```

_See code: [src/commands/hello/world.ts](https://github.com/wepie/myls/blob/v0.0.0/src/commands/hello/world.ts)_

## `myls help [COMMAND]`

Display help for myls.

```
USAGE
  $ myls help [COMMAND...] [-n]

ARGUMENTS
  [COMMAND...]  Command to show help for.

FLAGS
  -n, --nested-commands  Include all nested commands in the output.

DESCRIPTION
  Display help for myls.
```

_See code: [@oclif/plugin-help](https://github.com/oclif/plugin-help/blob/v6.2.37/src/commands/help.ts)_

## `myls plugins`

List installed plugins.

```
USAGE
  $ myls plugins [--json] [--core]

FLAGS
  --core  Show core plugins.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  List installed plugins.

EXAMPLES
  $ myls plugins
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/index.ts)_

## `myls plugins add PLUGIN`

Installs a plugin into myls.

```
USAGE
  $ myls plugins add PLUGIN... [--json] [-f] [-h] [-s | -v]

ARGUMENTS
  PLUGIN...  Plugin to install.

FLAGS
  -f, --force    Force npm to fetch remote resources even if a local copy exists on disk.
  -h, --help     Show CLI help.
  -s, --silent   Silences npm output.
  -v, --verbose  Show verbose npm output.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Installs a plugin into myls.

  Uses npm to install plugins.

  Installation of a user-installed plugin will override a core plugin.

  Use the MYLS_NPM_LOG_LEVEL environment variable to set the npm loglevel.
  Use the MYLS_NPM_REGISTRY environment variable to set the npm registry.

ALIASES
  $ myls plugins add

EXAMPLES
  Install a plugin from npm registry.

    $ myls plugins add myplugin

  Install a plugin from a github url.

    $ myls plugins add https://github.com/someuser/someplugin

  Install a plugin from a github slug.

    $ myls plugins add someuser/someplugin
```

## `myls plugins:inspect PLUGIN...`

Displays installation properties of a plugin.

```
USAGE
  $ myls plugins inspect PLUGIN...

ARGUMENTS
  PLUGIN...  [default: .] Plugin to inspect.

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Displays installation properties of a plugin.

EXAMPLES
  $ myls plugins inspect myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/inspect.ts)_

## `myls plugins install PLUGIN`

Installs a plugin into myls.

```
USAGE
  $ myls plugins install PLUGIN... [--json] [-f] [-h] [-s | -v]

ARGUMENTS
  PLUGIN...  Plugin to install.

FLAGS
  -f, --force    Force npm to fetch remote resources even if a local copy exists on disk.
  -h, --help     Show CLI help.
  -s, --silent   Silences npm output.
  -v, --verbose  Show verbose npm output.

GLOBAL FLAGS
  --json  Format output as json.

DESCRIPTION
  Installs a plugin into myls.

  Uses npm to install plugins.

  Installation of a user-installed plugin will override a core plugin.

  Use the MYLS_NPM_LOG_LEVEL environment variable to set the npm loglevel.
  Use the MYLS_NPM_REGISTRY environment variable to set the npm registry.

ALIASES
  $ myls plugins add

EXAMPLES
  Install a plugin from npm registry.

    $ myls plugins install myplugin

  Install a plugin from a github url.

    $ myls plugins install https://github.com/someuser/someplugin

  Install a plugin from a github slug.

    $ myls plugins install someuser/someplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/install.ts)_

## `myls plugins link PATH`

Links a plugin into the CLI for development.

```
USAGE
  $ myls plugins link PATH [-h] [--install] [-v]

ARGUMENTS
  PATH  [default: .] path to plugin

FLAGS
  -h, --help          Show CLI help.
  -v, --verbose
      --[no-]install  Install dependencies after linking the plugin.

DESCRIPTION
  Links a plugin into the CLI for development.

  Installation of a linked plugin will override a user-installed or core plugin.

  e.g. If you have a user-installed or core plugin that has a 'hello' command, installing a linked plugin with a 'hello'
  command will override the user-installed or core plugin implementation. This is useful for development work.


EXAMPLES
  $ myls plugins link myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/link.ts)_

## `myls plugins remove [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ myls plugins remove [PLUGIN...] [-h] [-v]

ARGUMENTS
  [PLUGIN...]  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ myls plugins unlink
  $ myls plugins remove

EXAMPLES
  $ myls plugins remove myplugin
```

## `myls plugins reset`

Remove all user-installed and linked plugins.

```
USAGE
  $ myls plugins reset [--hard] [--reinstall]

FLAGS
  --hard       Delete node_modules and package manager related files in addition to uninstalling plugins.
  --reinstall  Reinstall all plugins after uninstalling.
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/reset.ts)_

## `myls plugins uninstall [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ myls plugins uninstall [PLUGIN...] [-h] [-v]

ARGUMENTS
  [PLUGIN...]  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ myls plugins unlink
  $ myls plugins remove

EXAMPLES
  $ myls plugins uninstall myplugin
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/uninstall.ts)_

## `myls plugins unlink [PLUGIN]`

Removes a plugin from the CLI.

```
USAGE
  $ myls plugins unlink [PLUGIN...] [-h] [-v]

ARGUMENTS
  [PLUGIN...]  plugin to uninstall

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Removes a plugin from the CLI.

ALIASES
  $ myls plugins unlink
  $ myls plugins remove

EXAMPLES
  $ myls plugins unlink myplugin
```

## `myls plugins update`

Update installed plugins.

```
USAGE
  $ myls plugins update [-h] [-v]

FLAGS
  -h, --help     Show CLI help.
  -v, --verbose

DESCRIPTION
  Update installed plugins.
```

_See code: [@oclif/plugin-plugins](https://github.com/oclif/plugin-plugins/blob/v5.4.56/src/commands/plugins/update.ts)_
<!-- commandsstop -->
