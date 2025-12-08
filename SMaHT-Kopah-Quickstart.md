> ⚠️ Examples use Youngjun Kwon's uwnetid (yjkwon5) - replace yjkwon5 with your uwnetid.

---

## 📑 Table of Contents
- [Working effectively on hyak](#working-effectively-on-hyak)
- [Install rclone](#install-rclone)
- [Configure rclone](#configure-rclone)
- [List content on Kopah](#list-content-on-kopah)
- [Create your first bucket; add content](#create-your-first-bucket-add-content)
- [Copy data from Kopah to your cwd](#copy-data-from-kopah-to-your-cwd)
- [Copy files and folders to Kopah](#copy-files-and-folders-to-kopah)
- [Pipe data directly into Kopah](#pipe-data-directly-into-kopah)
- [Stream data from Kopah](#stream-data-from-kopah)
- [Copying symlinks](#copying-symlinks)
- [Delete files and folders](#delete-files-and-folders)
- [List all buckets](#list-all-buckets)
- [Check bucket size](#check-bucket-size)
- [Create a presigned URL](#create-a-presigned-url)
- [Mount directories](#mount-directories)
- [Space allocations](#space-allocations)


---
## Working effectively on hyak ##
1. Your home directory is tiny by today's standards, and you will run into problems. Take the time to set up a real workspace by following [these instructions](https://github.com/StergachisLab/Miscellaneous_lab_wiki/wiki/Dealing-with-the-home-directory-size-limitations).
  but replace the directory shown in: `mkdir -p /mmfs1/gscratch/stergachislab/${USER}` with our smaht directory: `mkdir -p /mmfs1/gscratch/smaht/${USER}`.

2. Install conda (miniconda3).  Follow the [installer instructions](https://docs.anaconda.com/miniconda/install/#quick-command-line-install) for Linux.  When you select the install location, choose somewhere other than your home directory (the default).  I would choose: /mmfs1/gscratch/smaht/${USER}/tools/miniconda3

---

## Install rclone

    conda create -n rclone
    conda activate rclone
    conda install conda-forge::rclone

---

## Configure rclone

Create `~/.config/rclone/rclone.conf`

    [k_smaht]
    type = s3
    provider = Ceph
    access_key_id = <find key in ~/kopah_smaht>
    secret_access_key = <find key in ~/kopah_smaht>
    endpoint = https://s3.kopah.uw.edu

    [k_smaht_reader]
    type = s3
    provider = Ceph
    access_key_id = <find key in ~/kopah_smaht_reader>
    secret_access_key = <find key in ~/kopah_smaht_reader>
    endpoint = https://s3.kopah.uw.edu

💡 `k_` prefix helps you remember these are Kopah keys.<br/>
💡 You can rename `k_smaht_reader` to `k_sr` or something else short if you prefer.<br/>
💡 You may not yet have ~/kopah_smaht_reader but we can get those for you.

---

## List content on Kopah

    rclone lsf k_smaht:smaht/

## rclone listing commands

- `rclone lsf` — lists **files and directories** at the given level (non-recursive)
- `rclone lsd` — lists **only directories** at the given level (non-recursive)
- `rclone ls` — **recursively lists** all files starting at the given level, including file sizes


---

## Create your first bucket; add content

    (using yjkwon5 as our example person)

    echo "hello world" > hello.txt
    rclone copy hello.txt k_smaht:smaht/analysis/yjkwon5/
    rclone ls k_smaht:smaht/analysis/yjkwon5

---

## Copy data from Kopah to your cwd

    rm hello.txt # verify nothing local
    rclone copy k_smaht:smaht/analysis/yjkwon5 .

---

## Copy files and folders to Kopah

Copy bam files, dereferenced symlinks to bam files, or entire folders to Kopah

    rclone copy . k_smaht:smaht/analysis/yjkwon5/proj1/ --include "*.bam"
    rclone copy -L . k_smaht:smaht/analysis/yjkwon5/proj2/dereferenced-symlinks/ --include "*.bam"
    rclone copy myfolder/ k_smaht:smaht/analysis/yjkwon5/proj3/

💡 add `--progress --stats=10s` to end of copy command to see upload/download progress.<br/>

---

## Pipe data directly into Kopah

You can pipe data directly to Kopah without creating a local file.

    echo "hello world!" | rclone rcat k_smaht:smaht/analysis/yjkwon5/proj1/ok.txt
    ./my-script.sh input.bam | rclone rcat k_smaht:smaht/analysis/yjkwon5/proj2/output.bam

---

## Stream data from Kopah

    rclone cat k_smaht:smaht/analysis/yjkwon5/proj1/ok.txt # prints hello world!
    rclone cat k_smaht:smaht/analysis/yjkwon5/proj2/output.bam | ft validate

---

## Copying symlinks

Upload actual (dereferenced) files:

    rclone copy -L path-to-hyak-symlink k_smaht:smaht/analysis/yjkwon5/my-fancy-directory/

Upload as pseudo-symlinks:

    rclone copy path-to-hyak-symlink k_smaht:smaht/analysis/yjkwon5/dir-with-symlink-files/ --links

---

## Delete files and folders

Delete one file:

    rclone delete k_smaht:smaht/analysis/yjkwon5/subfolder1/bye.txt

Delete recursively:

    rclone purge k_smaht:smaht/analysis/yjkwon5/subfolder2

---

## List all buckets

    rclone lsd k_smaht:

---

## Check bucket size

    rclone size k_smaht:smaht/

---

## Create a presigned URL

Create a hyperlink to private data that expires:

    rclone link k_smaht:smaht/data/hic/SMaHT_001/lib_208871_sample_1676947_S1_L008_R2_001.fastq.gz

For a whole folder:

    tar -czf everything.tgz <my-directory>
    rclone copy everything.tgz k_smaht:smaht/analysis/yjkwon5/proj1/
    rm everything.tgz # local
    rclone link k_smaht:smaht/analysis/yjkwon5/proj1/everything.tgz

---

## Mount directories

Run /mmfs1/gscratch/smaht/sjn/proj/mount-kopah/mount-kopah.tcsh or copy the script below to modify.
Run again with -u option to unmount directories.

```tcsh
#!/bin/tcsh -ef
# author : sjn

set buckets = (smaht)
set reader = k_smaht

set opts = "[-u|--unmount]"
set usage = `echo "$0:t $opts"`

@ do_unmount = 0
foreach param (`seq 1 $#argv`)
  set val = $argv[$param]
  if ( "--help" == "$val" ) then
    echo "$usage"
    exit 0
  else if ( "-u" == "$val" || "--unmount" == "$val" ) then
    @ do_unmount = 1
  else
    printf "Unknown option %s\n\n" $val
    echo "$usage"
    exit -1
  endif
end

set here = `pwd`

foreach b ($buckets)
  set target = "$here/mnt.$b"
  mkdir -p $target
  @ is_mounted = `mount | awk -v path="$target" '$0 ~ path { found=1 } END { print found }'`

  if ( $do_unmount == 0 ) then # mount
    if ( $is_mounted != 0 ) then
      echo "Already mounted: $here/mnt.$b"
    else
      rclone mount $reader":"$b $target \
        --read-only \
        --daemon \
        --vfs-cache-mode full \
        --vfs-cache-max-size 100G \
        --vfs-read-chunk-size 64M \
        --vfs-read-chunk-size-limit 1G
        --dir-cache-time=5m \
        --attr-timeout=60s \
        --log-file=$here/rclone.mnt.$b.log \
        --log-level=INFO
    endif
  else # do_unmount
    if ( $is_mounted != 0 ) then
      fusermount -u $target
    endif
  endif
end

exit 0
```

---

## Space allocations

We have 180 TB total which can increase.

| User          |     Quota    |  Used  |
|---------------|--------------|--------|
| smaht         | 180TB/163TiB | 62TiB  |


---