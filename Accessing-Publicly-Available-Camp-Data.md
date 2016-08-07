Legacy access: http://data.astronomycamp.org/


## Public data google cloud bucket:

### install gcsfuse 
(https://github.com/GoogleCloudPlatform/gcsfuse/blob/master/docs/installing.md)

    export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`
    echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
    curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install gcsfuse
    
gcsfuse Trouble? make sure to add path to cert (https://stackoverflow.com/questions/3160909/how-do-i-deal-with-certificates-using-curl-while-trying-to-access-an-https-url) _to .bashrc_

    # fix CURL certificates path
    export CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
   

### Connect to astronomy camp data bucket:

     gcloud init
     sudo mkdir /mnt/astronomy_camp_bucket
     sudo chmod a+w /mnt/astronomy_camp_bucket/
     gcsfuse astronomy_camp_data /mnt/astronomy_camp_bucket/
