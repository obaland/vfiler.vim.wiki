## Introduction
As a basis for configuration, you need to run `require'vfiler/config'.setup()` in your personal settings.  
Configurations consist of `options` to customize behavior and information, and `mappings` to customize keymaps.
```lua
-- Example
require'vfiler/config'.setup {
  options = {
    auto_cd = false,
    auto_resize = false,
    columns = 'indent,icon,name,mode,size,time',
    --
    git = {
      enabled = true,
      ignored = true,
      untracked = true,
    },
    preview = {
      layout = 'floating',
      width = 0,
      height = 0,
    },
  },

  mappings = {
    ['.'] = action.toggle_show_hidden,
    ['<BS>'] = action.change_to_parent,
    --
    ['P'] = action.paste,
    ['S'] = action.change_sort,
    ['U'] = action.clear_selected_all,
    ['YY'] = action.yank_name,
  },
}
```

## Options
The options are:
| Name | Description | Type | Default | Command option format |
| ---- | ---- | ---- | ---- | ---- |
| auto_cd | Change the working directory while navigating with vfiler. | boolean | false | -auto-cd |
| auto_resize | Enabled, it will automatically resize to the size specified by `width` and `height` options. | boolean | false | -auto-resize |
| columns | Specify the vfiler columns. see [Column configuration](#column-configuration) | string | "indent,icon,name,mode,size,time" | -columns={column1,column2,...} |
| git.enabled | Handles Git information. | boolean | true | -git-enabled |
| git.ignored | Include Git ignored files. | boolean | true | -git-ignored |
| git.untracked | Include Git untracked files. | boolean | true | -git-untracked |
| header | Display the header line. | boolean | true | -header |
| keep | Keep the vfiler window with the open action. | boolean | false | -keep |
| listed | Display the vfiler buffer in the buffer list. | boolean | true | -listed |
| name | Specifies a buffer name. NOTE: Buffer name must contain spaces. | name | "" | -name={buffer-name} |
| new | Create new vfiler buffer. | boolean | false | -new |

## Column configuration
vfiler.vim supports several columns.  
You can change each column to show or hide, and also change the display order.