- [TexturePacker](https://www.codeandweb.com/texturepacker) - 图集打包工具
- [OBS Studio](https://obsproject.com) - 录屏工具
- [diagrams.net](https://www.diagrams.net/) - 在线绘制图表
  - [如何使用Mermaid语法创建图表](https://www.diagrams.net/blog/mermaid-diagrams)
  - [如何使用text文本来创建图表](https://www.diagrams.net/blog/insert-from-text)
- [Tmux](https://github.com/tmux/tmux/wiki)
  - [Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)

    安装步骤：
    - 执行 `git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm`
    - 复制以下内容到 `~/.tmux.conf` （没有则创建）
    ```
    # 开启鼠标模式
    set-option -g mouse on

    # List of plugins
    set -g @plugin 'tmux-plugins/tpm'
    set -g @plugin 'tmux-plugins/tmux-sensible'
    set -g @plugin 'tmux-plugins/tmux-resurrect'
    set -g @plugin 'tmux-plugins/tmux-continuum'

    # 15分钟保存一次
    set -g @continuum-save-interval '15'
    set -g @continuum-restore 'on'
    set -g @resurrect-capture-pane-contents 'on'

    # Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
    run '~/.tmux/plugins/tpm/tpm'
    ```
    - 执行 `~/.tmux/plugins/tpm/bin/install_plugins`
  - `prefix` 默认 Ctrl + b
  - `prefix + S` 保存
  - `prefix + R` 恢复
  - 启用鼠标模式后，需要按住 `Shift` 键来使用原始右键菜单