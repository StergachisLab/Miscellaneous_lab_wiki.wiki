Here's some information on Lolo storage: 

* How can I find out what files I have already got on lolo?

Below abc is your userid and xyz is your hyak group.

```
ssh [abc@lolo.uw.edu](mailto:abc@lolo.uw.edu)
cd /archive/hyak/xyz/abc 
ls
```

* How can I copy files from hyak to lolo and from lolo to hyak?

Below abc is your userid and xyz is your hyak group.

Hyak groups have disk space on lolo  at /archive/hyak/xyz .

Files on /archive/hyak/xyz should be 100MB or larger. You can use tar to create a single tar file from a directory and then use sftp or scp to copy the tar file to lolo.

Suppose the files that you want to transfer are in the directory mydir. Use below command to tar the files:
```
tar -cvf mydir.tar mydir
```


1. Method 1 sftp

Use below commands from the hyak login node to sftp a tar file from hyak to lolo.
```
sftp [abc@lolo.uw.edu](mailto:abc@lolo.uw.edu)
mkdir /archive/hyak/xyz/abc  (Do this only once.)
cd /archive/hyak/xyz/abc 
put mydir.tar 
quit
```
If you want to get a file from lolo to hyak then use "get mydir.tar" instead of "put mydir.tar" in above steps.



2. Method 2 scp

Use below commands from the hyak login node to scp a tar file from hyak to lolo.
```
scp mydir.tar [abc@lolo.uw.edu](mailto:abc@lolo.uw.edu):/archive/hyak/xyz/abc   
```

If you want to get a file from lolo to hyak then use below commands from the hyak login node as shown below (Note the dot at the end):
```
scp [abc@lolo.uw.edu](mailto:abc@lolo.uw.edu):/archive/hyak/xyz/abc/mydir.tar .
```