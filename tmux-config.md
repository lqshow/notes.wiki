## Tmux config file
located at ~/.tmux.conf

***

## Configuration
```
set -g default-terminal "screen-256color"

# remap prefix to Control + x
set -g prefix C-x
unbind C-b
bind C-x send-prefix

# copy-mode
setw -g mode-keys vi

# set mouse on
set -g mouse on
#set -g mouse-select-pane on

# reloaded
bind R source-file ~/.tmux.conf\; display "Reloaded!"

# force a reload of the config file
unbind r
bind r source-file ~/.tmux.conf

# quick pane cycling
unbind ^A
bind ^A select-pane -t :.+

# set status-bar color
set -g status-fg white
set -g status-bg black  

# set window-status
setw -g window-status-fg cyan  
setw -g window-status-bg default  
setw -g window-status-attr dim 
setw -g window-status-current-fg white  
setw -g window-status-current-bg red  
setw -g window-status-current-attr bright  

# set statusbar
set -g status-left-length 40  
set -g status-left "#[fg=green]#S #[fg=yellow]W[#I] #[fg=cyan]P[#P]"  
set -g status-right '#[fg=deault] Batt: #{battery_icon} #{battery_percentage} #{battery_remain} | %a %h-%d %H:%M '
set -g status-interval 60  
set -g status-justify centre

# add plugins
run-shell ~/.tmux/tmux-resurrect/resurrect.tmux
run-shell ~/.tmux/tmux-battery/battery.tmux
run-shell ~/.tmux/tmux-continuum/continuum.tmux

# set Tmux Continuum
set -g @continuum-save-interval '60'
```
## Reference
* https://wiki.archlinux.org/index.php/Tmux
