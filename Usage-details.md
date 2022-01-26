## Introduction
There are two ways to start vfiler: starting from a command and starting from a Lua function.

## Command usage
    :VFiler [{options}...] [{path}]
If `{path}` is not specified, it will start in the current directory.<br>
`{options}` are options for the behavior of vfiler.

### Command options
Command options are in the form starting with `-`.<br>
For flag options, prefixing them with `-no-{option-name}` disables the option.
> If you use both `{option-name}` and `-no-{option-name}` in the same vfiler buffer, it is undefined.

Please see the [Configurations - Options](https://github.com/obaland/vfiler.vim/wiki/configurations#options) for details.

#### Examples
    :VFiler -auto-cd -auto-resize -keep -layout=left -name=explorer -width=30 columns=indent,icon,name
    :VFiler -no-git-enabled

### Command and configuration options
The names of the command options and the configuration options by `require'vfiler/config'.setup()` are very similar. <br>
Also, the meaning is exactly the same.<br>
The setting by `require'vfiler/config'.setup()` is the default setting, and the command option is different in that it overrides the default setting and starts vfiler.

#### Examples
| Configuration option | Command option |
| ---- | ---- |
| name = 'buffer-name' | -name=buffer-name |
| auto_cd = true | -auto-cd |
| auto_cd = false | -no-auto-cd |
| git.ignored = true | -git-ignored |
| git.ignored = false | -no-git-ignored |

###

## Lua function usage
Starting vfiler with Lua function:
```lua
require'vfiler'.start(path, configs)
```
Here `path` is any directory path string. If omitted or an empty string, it will be started as the current directory.<br>
The `configs` is a configuration table with the same configuration as `require'vfiler/config'.setup()`. If you omit `configs`, the default settings will be applied. <br>
It is possible to change the behavior according to the situation by specifying it when you want to start with a setting different from the default setting.

See [Configurations](https://github.com/obaland/vfiler.vim/wiki/configurations) for details on the configurations.

### Example
```lua
-- Start by partially changing the configurations from the default.
local action = require'vfiler/action'
local configs = {
  options = {
    name = 'myfiler',
    preview = {
      layout = 'right',
    },
  },

  mappings = {
    ['<C-l>'] = action.open_tree,
    ['<C-h>'] = action.close_tree_or_cd,
  },
}

-- Start vfiler
require'vfiler'.start(dirpath, configs)
```

