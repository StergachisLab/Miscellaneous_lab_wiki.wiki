# `.bashrc` additions
## For easy project sharing add this to your `.bashrc`
```
umask 002
```

# Better history with the up arrow in shell
For better history text completion in bash add the following to `~/.inputrc`:
```
# Press up-arrow for previous matching command
"\e[A":history-search-backward
# Press down-arrow for next matching command
"\e[B":history-search-forward
```
see for details: https://unix.stackexchange.com/questions/96510/search-for-a-previous-command-with-the-same-prefix-when-i-press-up-at-a-shell-pr

# `ssh` tips
Want to only ssh in once per terminal, add this to a file called ~/.ssh/config  to set up something called a controlmaster .
```
Host stergachis
  HostName klone.hyak.uw.edu    
  User mvollger
  controlmaster auto
  controlpath /tmp/ssh-ster-%r@h:%p
  ServerAliveInterval 60
  ForwardAgent yes 
```
modify your user name, and then type:
```
ssh stergachis
```
and then all subsequent calls to
```
ssh stergachis
```
won’t require that you login as long as the first session is still open.