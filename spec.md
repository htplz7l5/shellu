### remote shell line editor v2

- this is way to move some of shell's ui (prompt, the line editor, completions) into the external program (called shellu)
- goal is to improve latency over ssh. so each keystore doesn't have to travel through network
- some specs:
  - jsonrpc based protocol
  - the fd for this protocol to shell as fd 3
  - fd 0, 1, 2 will still be tty, which will happened normally by shell - (think job control, process groups, spawning commands)
  - only thing change is how humans interact with the shell
  - attempt to keep it one way protocol: only shellu calls method on the shell
  - initial we will only support nushell as shell
  - rust library for both server (shell) and client (shellu)
  - the current command editor will be highlighted by treesitter in shellu
  - some methods I can imagine:
    - run_command()
    - completions(prefix: string, suffix: string) // or maybe something else
    - search_history()
    - ctrlc()?
  - initially shellu might be tui itself - but running locally - outside shell
  - but long term plan is for shellu to become a gui and no longer limited by terminal
  - even longer term plan might be to run each command in separate pty and passing pty fd in run_command

  from claude:
  Like tmux horizontal split 90/10
  Top 90%: passthrough SSH PTY output
  Bottom 10%: shellu editing UI with tree-sitter highlighting
  shellu doesn't interact with TTY at all
  Two panes don't fight with each other

  Connection:

  shellu starts shell over SSH subprocess (for simplicity)
  SSH channel forwarding for fd 3
