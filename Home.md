# eelua 文档

## 安装后目录结构说明

```
EverEdit/
  lua51.dll
  plugin/
    eelua.dll
  eelua/
    eelua_init.lua  # 启动初始化脚本
    eeluarc.lua     # 用户自定义配置脚本
    plugins/        # 自定义插件脚本
    scripts/        # 显示在 “扩展” -> “插件” -> “lua scripts” 下的脚本文件
```

## 命令窗口 lua 命令

打开命令窗口 <kbd>C+K, C</kbd>，输入 `lua print("hello world")` 即可。

你可以在这里执行一小段代码，除了内置的 lua 命令，还支持用户自定义命令处理逻辑。

## 快捷键命令

默认提供了 `pl_eelua_execute_current_file` 命令，执行当前打开的 lua 脚本文件。

自带的插件示例 plugins\ctrlp.lua 提供了 `pl_ctrlp` 命令，用于列出当前工程下的文件列表、在工程下搜索文件内容（需要 ripgrep 支持，有需要请自行下载并将其加到环境变量 PATH 下）

通过菜单『工具』→『设置』→『快捷键』打开「快捷键」窗口，在最下方将上面命令绑定到自己熟悉的快捷键上。

比如将 `pl_eelua_execute_current_file` 绑定到 <kbd>C+F5</kbd> 或者 <kbd>F5</kbd> 上，将 `pl_ctrlp` 绑定到 <kbd>C+P</kbd> 上。



