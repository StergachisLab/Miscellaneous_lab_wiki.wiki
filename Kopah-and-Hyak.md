## Working effectively on hyak ##
1. Your home directory is tiny by today's standards, and you will run into problems. Take the time to set up a real workspace by following [these instructions](https://github.com/StergachisLab/Miscellaneous_lab_wiki/wiki/Dealing-with-the-home-directory-size-limitations).
  but replace the directory shown in: `mkdir -p /mmfs1/gscratch/stergachislab/${USER}` with our smaht directory: `mkdir -p /mmfs1/gscratch/smaht/${USER}`.

2. Install conda (miniconda3).  Follow the [installer instructions](https://docs.anaconda.com/miniconda/install/#quick-command-line-install) for Linux.  When you select the install location, choose somewhere other than your home directory (the default).  I would choose: /mmfs1/gscratch/smaht/${USER}/tools/miniconda3

3. Install aws cli in a new conda environment.  You will be prompted a couple of times; the answer is usually the default (yes).<br/>
```conda create -n aws```<br/>
```conda activate aws```<br/>
```conda install conda-forge::awscli```

<hr/>

## Set up credentials to work with Kopah cloud storage ##
1. `ssh my-uw-netid@klone.hyak.uw.edu` \# Log into hyak using your uw-netid
2. `mkdir -p ~/.aws` \# Directory where you will keep your cloud credentials
3. `cat ~/kopah_smaht` \# Plug in the 2 access key values in step 4 for \<Your Access Key\> and \<Your Secret Key\>.
4. Create and save file `~/.aws/credentials` with the following content:
  ```
  [smaht]
  aws_access_key_id = <Your Access Key>
  aws_secret_access_key = <Your Secret Key>
  ```
5. Create and save file `~/.aws/config` with the following content **:
```
  [profile smaht]
  region = us-west-2
  output = json

  endpoint_url = https://s3.kopah.orci.washington.edu
```
6. `chmod -R 600 ~/.aws` \# The files in this dir should only be readable by you

** note: you can use a different profile name, such as kopah.  When you use aws cli, you will use that profile name with --profile.

<hr/>

## Interact with Kopah's smaht bucket ##
1. `conda activate aws` \# activate your conda environment<br/>
2. `aws s3 ls --profile smaht` \# list all buckets that you have access to (should just show 1 bucket named smaht)<br/>
3. `aws s3 ls s3://smaht/ --profile smaht` \# see what is inside of bucket s3://smaht
3. `printf "hello world\n" > ok.${USER}.txt` \# create a small file
4. `aws s3 cp ok.${USER}.txt s3://smaht/analysis/${USER}/ --profile smaht` \# upload it to the smaht bucket
5. `aws s3 ls s3://smaht/analysis/${USER}/ --profile smaht` \# see your file on Kopah under smaht/analysis/your-uw-netid/

** if you used a different profile name, such as kopah, use that as your value for --profile

Your access keys can work from your local machine too. You do not need to be logged into hyak in order to interact with Kopah's smaht bucket.

<hr/>

## Other tools ##
There are several utilities out there that can take the place of aws cli, some with real advantages.  `rclone` is a very powerful tool that works with many data repositories, not just s3.  `s5cmd` is fast but too buggy for my tastes, whereas `s3cmd` seems more mature.