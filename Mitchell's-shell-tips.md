# `.bashrc` additions
## for easy project sharing
add this to your `.bashrc`
```
umask 002
```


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