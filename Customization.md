## Introduction
As a basis for configuration, you need to run `require'vfiler/config'.setup()` in your personal settings.<br>
There are two main types of configurations, `options` and `mappings`.

### vfiler setup structure
``` lua
local action = require('vfiler/action')
require('vfiler/config').setup {
  options = {
    -- Default configuration for vfiler goes here:
    -- option_key = value,
  },
  
  mappings = {
    -- Associate the action with the key mapping.
    -- Set the key string and action as a key-value pair.

    -- map actions.change_to_parent to <C-h> (default: <BS>)
    ['<C-h>'] = action.change_to_parent
  },
}
```

## Default configurations
```lua
-- following options are the default
require'vfiler/config'.setup {
  options = {
    auto_cd = false,
    auto_resize = false,
    columns = 'indent,icon,name,mode,size,time',
    header = true,
    keep = false,
    listed = true,
    name = '',
    show_hidden_files = false,
    sort = 'name',
    layout = 'none',
    width = 90,
    height = 30,
    new = false,
    quit = true,
    row = 0,
    col = 0,
    blend = 0,
    border = 'rounded',
    zindex = 200,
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
    ['<C-l>'] = action.reload,
    ['<C-p>'] = action.toggle_auto_preview,
    ['<C-r>'] = action.sync_with_current_filer,
    ['<C-s>'] = action.toggle_sort,
    ['<CR>'] = action.open,
    ['<S-Space>'] = function(vfiler, context, view)
      action.toggle_select(vfiler, context, view)
      action.move_cursor_up(vfiler, context, view)
    end,
    ['<Space>'] = function(vfiler, context, view)
      action.toggle_select(vfiler, context, view)
      action.move_cursor_down(vfiler, context, view)
    end,
    ['<Tab>'] = action.switch_to_filer,
    ['~'] = action.jump_to_home,
    ['*'] = action.toggle_select_all,
    ['\\'] = action.jump_to_root,
    ['cc'] = action.copy_to_filer,
    ['dd'] = action.delete,
    ['gg'] = action.move_cursor_top,
    ['b'] = action.list_bookmark,
    ['h'] = action.close_tree_or_cd,
    ['j'] = action.loop_cursor_down,
    ['k'] = action.loop_cursor_up,
    ['l'] = action.open_tree,
    ['mm'] = action.move_to_filer,
    ['p'] = action.toggle_preview,
    ['q'] = action.quit,
    ['r'] = action.rename,
    ['s'] = action.open_by_split,
    ['t'] = action.open_by_tabpage,
    ['v'] = action.open_by_vsplit,
    ['x'] = action.execute_file,
    ['yy'] = action.yank_path,
    ['B'] = action.add_bookmark,
    ['C'] = action.copy,
    ['D'] = action.delete,
    ['G'] = action.move_cursor_bottom,
    ['J'] = action.jump_to_directory,
    ['K'] = action.new_directory,
    ['L'] = action.switch_to_drive,
    ['M'] = action.move,
    ['N'] = action.new_file,
    ['P'] = action.paste,
    ['S'] = action.change_sort,
    ['U'] = action.clear_selected_all,
    ['YY'] = action.yank_name,
  },
}
```

## Options
| Name | Description | Type | Default | Command option format |
| ---- | ---- | ---- | ---- | ---- |
| `auto_cd` | Change the working directory while navigating with vfiler. | boolean | false | -auto-cd |
| `auto_resize` | Enabled, it will automatically resize to the size specified by `width` and `height` options. | boolean | false | -auto-resize |
| `columns` | Specify the vfiler columns. see [Column customization](#column-customization) | string | `indent,icon,name,mode,size,time` | -columns={column1,column2,...} |
| `git.enabled` | Handles Git information. | boolean | true | -git-enabled |
| `git.ignored` | Include Git ignored files. | boolean | true | -git-ignored |
| `git.untracked` | Include Git untracked files. | boolean | true | -git-untracked |
| `header` | Display the header line. | boolean | true | -header |
| `keep` | Keep the vfiler window with the open action. | boolean | false | -keep |
| `listed` | Display the vfiler buffer in the buffer list. | boolean | true | -listed |
| `name` | Specifies a buffer name. NOTE: Buffer name must contain spaces. | string | "" | -name={buffer-name} |
| `new` | Create new vfiler buffer. | boolean | false | -new |
| `preview.layout` | Specify the layout of the preview window. | string | `floating` | -preview-layout={type} |
|| `left`: Split to the left. ||||
|| `right`: Split to the right. ||||
|| `top`: Split to the top. ||||
|| `bottom`: Split to the bottom. ||||
|| `floating`: Floating window. ||||
| `preview.height` | The window height of the buffer whose layout is `top`, `bottom`, `floating`.<br> If you specify `0`, the height will be calculated automatically. | number | 0 | -preview-height={window-height} |
| `preview.width` | The window width of the buffer whose layout is `left`, `right`, `floating`.<br> If you specify `0`, the width will be calculated automatically. | number | 0 | -preview-width={window-width} |
| `show_hidden_files` | If enabled, Make hidden files visible by default. | boolean | false | -show-hidden-files |
| `layout` | Specify the layout of the window. | string | `none` | -layout={type} |
|| `left`: Split to the left. ||||
|| `right`: Split to the right. ||||
|| `top`: Split to the top. ||||
|| `bottom`: Split to the bottom. ||||
|| `tab`: Create the new tabpage ||||
|| `floating`: Floating window. ||||
|| `none`: No split or floating ||||
| `height` | Set the height of the window.<br>It is a valid value when the window is splitted or floating by the `layout` option etc. | number | 0 | -height={window-height} |
| `width` | Set the width of the window.<br>It is a valid value when the window is splitted or floating by the `layout` option etc. | number | 0 | -width={window-width} |
| `row` | Set the row position to display the floating window.<br>If `0`, it will be set automatically according to the current window size.<br>Note: This option is valid only when the `layout` option is `floating`. | number | 0 | -row={window-row} |
| `col` | Set the column position to display the floating window.<br>If `0`, it will be set automatically according to the current window size.<br>Note: This option is valid only when the `layout` option is `floating`. | number | 0 | -col={window-column} |
| `blend` | Enables pseudo-transparency for a floating window.<br>Valid values are in the range of 0 for fully opaque window (disabled) to 100 for fully transparent background.<br>Values between 0-30 are typically most useful.<br>Note: This option is valid only when the `layout` option is `floating`. | number | 0 | -blend={value} |
| border | Style of window border.<br>Note: This option is valid only when the `layout` option is `floating`. | string | `rounded` | -border={type} |
| zindex | Stacking order.<br>floats with higher `zindex` go on top on floats with lower indices. Must be larger than zero.<br>Note: This option is valid only when the `layout` option is `floating`. | number | 200 | -zindex={value} |

## Mappings
vfiler also gives you the flexibility to customize your keymap.

### Change keymaps
If you don't like the default keymap, you can specify any key and the action for it in the mappings table.<br>
If there is no default keymap, it will be added.
```lua
local action = require('vfiler/action')
require('vfiler/config').setup {
  options = {
    -- Default configuration for vfiler goes here:
  },
  
  mappings = {
    -- Associate the action with the key mapping.
    -- Set the key string and action as a key-value pair.
    ['<C-h>'] = action.change_to_parent,
    ['<C-l>'] = action.open_tree,
    ['<C-c>'] = action.open_by_choose,
  },
}
```

### Unmap
You can remove the extra keymap.
```lua
-- Specify the key string you want to unmap. (e.g. '<CR>', 'h')
require'vfiler/config'.unmap(key)
```

### Clear keymaps
If you want to reassign the default keymap, you can delete all the default keymaps.
```lua
require'vfiler/config'.clear_mappings()
```
> However, please call the function before specifying the keymap.

## Column customization
vfiler.vim supports several columns.  
You can change each column to show or hide, and also change the display order.

### How to specify.
List the column names separated by commas.<br>
The display order is from the left side of the description.

### Column types
| Name | Description |
| ---- | ---- |
| `name` | File name. |
| `indent` | Tree indentaion. |
| `icon` | Icon such as directory, and marks. |
| `mode` | File mode. |
| `size` | File size. |
| `time` | File modified time. |
| `type` | File type. |
| `git` | Git status. |
| `space` | Space column for padding. |

### Example
#### Default
`columns = 'indent,icon,name,mode,size,time'`

![column-configurations-default](https://github.com/obaland/contents/blob/main/vfiler.vim/image-configurations-column-default.png?raw=true)

#### Reduce the columns
`columns = 'indent,name,size'`

![column-configurations-reduce](https://github.com/obaland/contents/blob/main/vfiler.vim/image-configurations-column-reduce.png?raw=true)

#### Change the order
`columns = 'indent,icon,name,time,mode,size'`

![column-configurations-order](https://github.com/obaland/contents/blob/main/vfiler.vim/image-configurations-column-order.png?raw=true)