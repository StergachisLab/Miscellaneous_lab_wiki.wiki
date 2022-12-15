# The problem
Our homes are limited to just 10GB! But lots of programs write to home and you will quickly find that you run out of space even if you never put things there. Errors due to running out of space here can be hard to find so I recommend considering this document!

# Soft linking common hidden folders
First make a dir for yourself on the lab volume:
```
mkdir -p /mmfs1/gscratch/stergachislab/${USER}
```
Then I recommend make these folders within that directory:
```
.cargo
.conda
.config
.cache
.ipython
.jupyter
.parallel
.rustup
.vim
.vscode-server
.vscode-R
```
Once these folder are made you can link them to your home folder e.g.:
```
ln -s /mmfs1/gscratch/stergachislab/${USER}/.cargo ~/.
```
If these folder already exist in your home first move them to the lab volume then soft link them back as shown above.

# conda
Just don't install conda in your home. It defaults there, but you will be much happier if you instead install it here:
```
/mmfs1/gscratch/stergachislab/${USER}
```





