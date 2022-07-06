# virtual_server for storing data on the web (both public, or only to members of our stergachis-lab group)

## Basics

The Stergachis lab has server space through UW to host files in a manner accessible to the internet. 
Currently it only allocates 1TB of space. Since it is currently more costly to host files there vs. Amazon S3,
we are limiting its usage as much as possible. 

If you require to use this space, please delete unneeded large files from it once they have served their purpose. 

To access this server space, log-in through a hyak session:

```
ssh username@phweb01.s.uw.edu
```

We have two folders, one for internal data (only members of stergachis-lab group) and one that is accessible to the public (if they have a link to the URL). 

```
cd /data/www/phweb01.s.uw.edu/internal
cd /data/www/phweb01.s.uw.edu/public
```

To transfer data to the server, either to the public or internal folders, use scp.

```
scp <username>@klone.hyak.uw.edu:<path/to/file> <path/to/dest>
scp user@klone.hyak.uw.edu:/gscratch/path/to/file.txt /data/www/phweb01.s.uw.edu/internal
```


To access from the web (to check public view), use the following URL:

```
phweb01.s.uw.edu/public
phweb01.s.uw.edu/internal
```

