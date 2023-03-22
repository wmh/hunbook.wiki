## control

* pane movement: `ctrl-b` + `arrow keys`
* pane toggle resize: `ctrl-b` + `z`
* pane toggle next layout: `ctrl-b` + `space`
* pane toggle layout: `ctrl-b` + `m-1~5` (`m` is `ESC` in MAC)
  * `m-1`: vertical split
  * `m-2`: horizontal split

## multi-panes example

```sh
#!/bin/bash

# Session Name
SESSION="wallet"
SESSIONEXISTS=$(tmux list-sessions | grep $SESSION)

# Only create tmux session if it doesn't already exist
if [ "$SESSIONEXISTS" = "" ]
then
    # Start New Session with our name
    tmux new-session -d -s $SESSION
    tmux split-window -h
    tmux split-window -h
    tmux split-window -h
    tmux split-window -h
    tmux split-window -h
    tmux select-layout tiled

    tmux select-pane -t 0
    tmux send-keys "gowe" C-m "make live" C-m
    tmux select-pane -t 1
    tmux send-keys "gowm" C-m "go run main.go" C-m
    tmux select-pane -t 2
    tmux send-keys "goentr" C-m "make live" C-m
    tmux select-pane -t 3
    tmux send-keys "gowc" C-m "go run main.go" C-m
    tmux select-pane -t 4
    tmux send-keys "goerg" C-m "go run main.go" C-m
    tmux select-pane -t 5
    tmux send-keys "gorg" C-m "go run main.go" C-m

    tmux set -g pane-border-status top
fi

# Attach Session, on the Main window
tmux attach-session -t $SESSION:0
```
