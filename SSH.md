OpenSSH
---

[Tmux](https://github.com/tmux/tmux/wiki) 
---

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
- 在正常终端模式下：
    - `tmux` 直接新建一会话，并进入
    - `tmux ls` 列出当前有哪些会话
    - `tmux a -t <编号>` 连接回之前的会话
- Tmux模式下：
    - `prefix` 默认 Ctrl + b
    - `prefix + S` 保存
    - `prefix + R` 恢复
    - 启用鼠标模式后，需要按住 `Shift` 键来使用原始右键菜单