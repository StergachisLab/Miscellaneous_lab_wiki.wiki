## ft-pipeline gotchas


***
### hiphase
<font color="red">Problem:</font> Error occurs when pulling the singularity image as shown below<br/>
Solution: A corrupt singularity image exists in your cache that needs to be removed<br/>
       ```
          rm -f /mmfs1/home/`whoami`/.local/share/containers/cache/
       ```

> Pulling singularity image docker://google/deepvariant:1.5.0.                                                                                                                                                                                  
> WorkflowError:                                                                                                                                                                                                                                
> Failed to pull singularity image from docker://google/deepvariant:1.5.0:                                                                                                                                                                      
> INFO:    Converting OCI blobs to SIF format                                                                                                                                                                                                   
> INFO:    Starting build...                                                                                                                                                                                                                    
> Getting image source signatures                                                                                                                                                                                                               
> Copying blob sha256:ff9c04d6f4fdbf7ee21a95fed7f66b0f0698b14a85616e4de50244179da2747f                                                                                                                                                          
> Copying blob sha256:ccc0633ad137acb30952dc1289a5cfc14df75a91fe6604b305755252305fd83b                                                                                                                                                          
> Copying blob sha256:7608715873ec5c02d370e963aa9b19a149023ce218887221d93fe671b3abbf58                                                                                                                                                          
> Copying blob sha256:5f25a39487ec2bac075fd79c69796e619b0aff4acca2f3e9cac29b1bc3144786                                                                                                                                                          
> Copying blob sha256:634688f8f57dc56c31dfc6892c48d15c610b2be83b3949172f832371a327a021                                                                                                                                                          
> Copying blob sha256:31c4e73f93e5498ede44a871f4c43e9c1c9a10343f4742d9f8ca0cea6fbbcf13                                                                                                                                                          
> panic: invalid page type: 21: 10                                                                                                                                                                                                              
>                                                                                                                                                                                                                                              
> goroutine 140 [running]:                                                                                                                                                                                                                      
> go.etcd.io/bbolt.(*Cursor).search(0xc000bfaea8, {0xc00022f250, 0x9, 0x10}, 0x203000?)                                                                                                                                                         
>        go.etcd.io/bbolt@v1.3.7/cursor.go:274 +0x299                                                                                                                                                                                          
> go.etcd.io/bbolt.(*Cursor).seek(0xc000bfaea8, {0xc00022f250?, 0x100c000bfae48?, 0x14d20c7807f8?})                                                                                                                                             
>        go.etcd.io/bbolt@v1.3.7/cursor.go:159 +0x36<br/>
>...

