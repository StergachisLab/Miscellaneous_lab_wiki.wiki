
`Globus` is a software to share and download files to/from your computer, or, in this case, our cluster. Main documentation can be found [here](https://docs.globus.org/how-to/globus-connect-personal-linux/), but if you still have questions, here are the main steps to follow to successfully set it up on the cluster:

1) Download the latest software version:
```
wget https://downloads.globus.org/globus-connect-personal/linux/stable/globusconnectpersonal-latest.tgz
```
2) Once retrieved, extract the tarball files:
```
$ tar xzf globusconnectpersonal-latest.tgz
# this will produce a versioned globusconnectpersonal directory
# replace `x.y.z` in the line below with the version number you see
$ cd globusconnectpersonal-x.y.z
```
3) After extraction, open the folder and setup the Endpoint. Run the setup command, 
click on login info, enter the auth code, setup endpoint name (for example: stergachislab):
```
cd globusconnectpersonal-3.1.6/
./globusconnectpersonal-3.1.6/globusconnectpersonal-setup
```

4) Edit the config path, point to the folder where the data will be pulled from/pushed to:
```
nano ~/.globusonline/lta/config-paths
# then, add a line with the path, and save. 
Example: /gscratch/stergachislab/user/data/globus/globus_data,0,1
```
5) Start/stop the service, then open the link provided by the colleague to retrieve the data from in your browser: 
```
./globusconnectpersonal -start &
```
6) Make sure to select the main folder (origin) and destination folders, then press Start to initiate the transfer.
Files will start showing up in the path defined on the config-paths file. 

![image](https://user-images.githubusercontent.com/2491396/177604606-ff2e351d-1929-4b89-81b6-7fca82a61731.png)

