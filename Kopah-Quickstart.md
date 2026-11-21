
> ⚠️ Examples use Sohny's uwnetid (mhsohny) - replace mhsohny with your uwnetid.

---

## 📑 Table of Contents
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
- [Check bucket or dir size](#check-bucket-or-dir-size)
- [Configure s3cmd](#configure-s3cmd)
- [Main bucket layout conventions](#main-bucket-layout-conventions)
- [Create a presigned URL](#create-a-presigned-url)
- [Public bucket/folder](#public-bucketfolder)
- [IGV data steps](#igv-data-steps)
- [Mount directories](#mount-directories)
- [Space allocations](#space-allocations)

---

<a name="install-rclone"></a>
## 🟣 Install rclone

There is a version already available at: /usr/bin/rclone<br/>
You can also add via conda if you prefer

    conda create -n rclone
    conda activate rclone
    conda install conda-forge::rclone

---

<a name="configure-rclone"></a>
## 🟣 Configure rclone

Create `~/.config/rclone/rclone.conf` (replace `mhsohny` with your uwnetid):

    [k_mhsohny]
    type = s3
    provider = Ceph
    access_key_id = <find key in ~/kopah_uwnetid>
    secret_access_key = <find key in ~/kopah_uwnetid>
    endpoint = https://s3.kopah.uw.edu
    use_already_exists = false
    compress = true

    [k_stergachis_reader]
    type = s3
    provider = Ceph
    access_key_id = <find key in ~/kopah_stergachis_reader>
    secret_access_key = <find key in ~/kopah_stergachis_reader>
    endpoint = https://s3.kopah.uw.edu
    use_already_exists = false
    compress = true

💡 `k_` prefix helps you remember these are Kopah keys.<br/>
💡 You can rename `k_stergachis_reader` to `k_sr` or something else short if you prefer.
  > ⚠️ Kopah sometimes downloads plain text/html files as gzipped files. 'compress = true' prevents that annoyance.

---

<a name="list-content-on-kopah"></a>
## 🟢 List content on Kopah

    rclone lsf k_stergachis_reader:userprod/

Should see (at least):

    data-store/
    production/
    web/

### rclone listing commands

- `rclone lsf` — lists **files and directories** at the given level (non-recursive)
- `rclone lsd` — lists **only directories** at the given level (non-recursive)
- `rclone lsl` — **recursively lists** all files starting at the given level, including file sizes and timestamps<br/><br/>
  💡 Adding `--list-fast` option helps speed up things if listing out a huge number of items.<br/>

---

<a name="create-your-first-bucket-add-content"></a>
## 🟢 Create your first bucket; add content

    echo "hello world" > hello.txt
    echo "bye world" > bye.txt
    rclone copyto hello.txt k_mhsohny:mhsohny/hello.txt
    rclone copyto bye.txt k_mhsohny:mhsohny/subfolder1/bye.txt
    rclone lsf k_mhsohny:mhsohny

---

<a name="copy-data-from-kopah-to-your-cwd"></a>
## 🟢 Copy data from Kopah to your cwd

    rm -f hello.txt # verify nothing local
    rclone copy k_mhsohny:mhsohny/hello.txt .

---

<a name="copy-files-and-folders-to-Kopah"></a>
## 🟢 Copy files and folders to Kopah

Copy bam files, dereferenced symlinks to bam files, or entire folders to Kopah

    rclone copy . k_mhsohny:mhsohny/data/ --include "*.bam"
    rclone copy -L . k_mhsohny:mhsohny/data/dereferenced-symlinks/ --include "*.bam"
    rclone copy myfolder/ k_mhsohny:mhsohny/myNewFolder/

💡 add `--progress --stats=10s` to end of copy command to see upload/download progress.<br/>

---

<a name="pipe-data-directly-into-kopah"></a>
## 🟢 Pipe data directly into Kopah

You can pipe data directly to Kopah without creating a local file.

    echo "hello world!" | rclone rcat k_mhsohny:mhsohny/projects/proj1/ok.txt
    ./my-script.sh input.bam | rclone rcat k_mhsohny:mhsohny/projects/proj2/output.bam

---

<a name="stream-data-from-kopah"></a>
## 🟢 Stream data from Kopah

    rclone cat k_mhsohny:mhsohny/projects/proj1/ok.txt # prints hello world!
    rclone cat k_mhsohny:mhsohny/projects/proj2/output.bam | ft validate

---

<a name="copying-symlinks"></a>
## 🟢 Copying symlinks

Upload actual (dereferenced) files:

    rclone copy -L path-to-hyak-symlink k_mhsohny:mhsohny/my-fancy-directory/

Upload as pseudo-symlinks:

    rclone copy path-to-hyak-symlink k_mhsohny:mhsohny/dir-with-symlink-files/ --links

Download a directory that includes pseudo-symlinks and automatically convert them back to symlinks:

    rclone copy k_mhsohny:mhsohny/dir-with-symlink-files/ . --links

---

<a name="delete-files-and-folders"></a>
## 🟢 Delete files and folders

Delete one file:

    rclone delete k_mhsohny:mhsohny/subfolder1/bye.txt

Delete recursively:

    rclone purge k_mhsohny:mhsohny/subfolder2/

---

<a name="list-all-buckets"></a>
## 🟢 List all buckets

    rclone lsd k_mhsohny:

---


<a name="check-bucket-or-dir-size"></a>
## 🟢 Check bucket or dir size

    rclone size k_mhsohny:mhsohny/

---

<a name="configure-s3cmd"></a>
## 🟣 Configure s3cmd

- **s3cmd** is installed at `/usr/bin/s3cmd`  
  *(Do not download from conda)*.

- You must create a `~/.s3cfg` file for s3cmd to work.
```
    [default]
    host_base = s3.kopah.uw.edu
    host_bucket = s3.kopah.uw.edu/%(bucket)
    use_https = True
    public_url_use_https = True
    # Login credentials
    access_key = <find key in ~/kopah_uwnetid>
    secret_key = <find key in ~/kopah_uwnetid>
```
  > ⚠️ Remarkably, it is imperative that the comment line '# Login credentials' is present as shown
---

<a name="main-bucket-layout-conventions"></a>
## 🟣 Main bucket layout conventions

Create your main bucket named after your uwnetid by copying up your first file if needed.

    rclone copy myfile.txt k_mhsohny:mhsohny/

Create a policy that allows stergachis_reader to read and download data from your bucket.  Save as policy.json.
```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowReaderListBucket",
          "Effect": "Allow",
          "Principal": { "AWS": "arn:aws:iam:::user/stergachis_reader" },
          "Action": [
            "s3:GetObject",
            "s3:ListBucket"
          ],
          "Resource": [
            "arn:aws:s3:::mhsohny",
            "arn:aws:s3:::mhsohny/*"
          ]
        }
      ]
    }
```

update policy:

    s3cmd setpolicy policy.json s3://mhsohny
    s3cmd setacl s3://mhsohny --acl-grant=read:stergachis_reader


Now others (in our lab) can read data in your bucket using k_stergachis_reader:

    rclone lsf k_stergachis_reader:mhsohny

---

<a name="create-a-presigned-url"></a>
## 🟢 Create a presigned URL

Link to private data which is good for 1 week by default.

    rclone link k_mhsohny:mhsohny/web/private/path-to-file.bam

For a whole folder:

    tar -czf everything.tgz <my-directory>
    rclone copy everything.tgz k_mhsohny:mhsohny/web/private/
    rm everything.tgz # local
    rclone link k_mhsohny:mhsohny/web/private/everything.tgz

---

<a name="public-bucketfolder"></a>
## 🟣 Public bucket/folder

Kopah is private by default. You can share private data via presigned URLs as described above.  
You can also make a public bucket or subfolder using an S3 bucket policy.

Here's a sample policy that allows public access to:
- `s3://sjn/web/public/`

There is a distinction between 'get' and 'list'.  In this example, I allow 'GetObject' but not 'ListBucket' to sjn/web/public/.
If I send a hyperlink to a file, someone can see it in their browser.  But, they cannot navigate through my directories.
This json file also shows that stergachis_reader can list private content in any of my buckets/folders.

Change sjn to your uwnetid.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sjn/web/public/*"
    },
    {
      "Sid": "AllowReaderListBucket",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam:::user/stergachis_reader" },
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::sjn",
        "arn:aws:s3:::sjn/*"
      ]
    }
  ]
}
```

See your current bucket policy:  
    `s3cmd info s3://sjn`

Set your bucket policy:  
    `s3cmd setpolicy public-policy.json s3://sjn`

---

<a name="igv-data-steps"></a>
## 🟣 IGV data steps

💡 You will need IGV version >= 2.19.2.  Download the [latest version](https://igv.org/doc/desktop/#DownloadPage/).<br/>
💡 If you want to view an IGV session file downloaded from Prod-Reporter, you only need to do step 4 here.<br/><br/>

1. Create bucket & set permissions (see [above](#main-bucket-layout-conventions)).
2. Upload data:

        rclone copy my-fave.bam k_mhsohny:mhsohny/igv/

3. Update ACLs:

        s3cmd setacl "s3://mhsohny/igv/*" --acl-grant=read:stergachis_reader
    or recursively:

        s3cmd setacl "s3://mhsohny/igv/" --acl-grant=read:stergachis_reader --recursive

4. On your local machine, set up credentials for stergachis_reader. IGV uses 2 files in ~/.aws/ on your local machine.<br/>

    a) create ~/.aws/config with the following content:
    ```
    [default]
    region = us-west-2
    output = json
    endpoint_url = https://s3.kopah.uw.edu
    ```

    b) create ~/.aws/credentials with the following content:<br/>
        (Two keys are the same as k_stergachis_reader in [Configure rclone](#configure-rclone))<br/>
    ```
    [default]
    aws_access_key_id = <your stergachis_reader Access Key>
    aws_secret_access_key = <your stergachis_reader Secret Key>
    ```
---

<a name="mount-directories"></a>
## 🟢 Mount directories

Put in your ~/.bashrc (then start a new terminal)

    export PATH=${PATH}:/mmfs1/gscratch/stergachislab/bin

Mount or unmount Kopah buckets (in cwd):

    kopah-mount
    kopah-unmount

The default buckets are your `uw-netid`, `userprod`, and `stergachis`.  You can pass in any bucket name(s) to override:

    kopah-mount hprc stergachis
    kopah-unmount hprc stergachis

---

<a name="space-allocations"></a>
## 🔵 Space allocations

We have 900 TB total.  Allocations can change easily through UW-IT.

You can check how much allocation you have used by typing  (replace mhsohny with your uwnetid): 

    rclone size k_mhsohny:

---


These are the current allocations and space used for lab-wide accounts.

| User          |     Quota    |  Used  |
|---------------|--------------|--------|
| absterga      | 0TB/0TiB     |   --   |
| asedeno       | 75TB/68.2TiB |   --   |
| blcs          | 2TB/1.8TiB   |   --   |
| bmallo        | 2TB/1.8TiB   |   --   |
| bohaczuk      | 2TB/1.8TiB   |   --   |
| chiyy         | 2TB/1.8TiB   |   --   |
| claflamm      | 10TB/9TiB    |   --   |
| dpomales      | 1TB/0.9TiB   |   --   |
| dubocd        | 1TB/0.9TiB   |   --   |
| galaxy        | 1TB/0.9TiB   |   --   |
| hprc          | 35TB/31.8TiB |  30TiB |
| mahsom        | 1TB/0.9TiB   |   --   |
| mhsohny       | 60TB/54.6TiB |   --   |
| minkinaa      | 5TB/4.5TiB   |   --   |
| mjohnso8      | 2TB/1.8TiB   |   --   |
| mvollger      | 2TB/1.8TiB   |   --   |
| olivecb       | 2TB/1.8TiB   |   --   |
| pguptax       | 1TB/0.9TiB   |   --   |
| prod-reporter | 1TB/0.9TiB   |   --   |
| public_google | 1TB/0.9TiB   |   --   |
| sjn           | 14TB/12.7TiB |   --   |
| smaht         | 313TB/284TiB | 282TiB |
| sqhang        | 5TB/4.5TiB   |   --   |
| stergachislab | 56TB/50.9TiB |  49TiB |
| swansoe       | 2TB/1.8TiB   |   --   |
| tdreal        | 1TB/0.9TiB   |   --   |
| userprod      | 297TB/270TiB | 245TiB |
| yhhc          | 5TB/4.5TiB   |   --   |
| zander82      | 1/0.9TiB     |   --   |


---