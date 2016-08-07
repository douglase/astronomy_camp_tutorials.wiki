
Configure a new instance with 

https://stharrold.github.io/20151208-ipynb-on-gce-from-chrome.html#fn:cat

setup remote:

    sudo apt-get update && sudo apt-get dist-upgrade
    sudo apt-get install bzip2
    wget http://repo.continuum.io/archive/Anaconda3-4.0.0-Linux-x86_64.sh
    bash Anaconda3-4.0.0-Linux-x86_64.sh 

add create private key or use gcloud.

start server on remote:

    jupyter notebook --port=8888  --no-browser --script 
    
on local:

    ssh -N -L localhost:8888:localhost:8888 user@ip_address

accessing public data bucket:
install gcsfuse 

    export GCSFUSE_REPO=gcsfuse-`lsb_release -c -s`
    echo "deb http://packages.cloud.google.com/apt $GCSFUSE_REPO main" | sudo tee /etc/apt/sources.list.d/gcsfuse.list
    curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install gcsfuse
    
gcsfuse Trouble? make sure to add path to cert (https://stackoverflow.com/questions/3160909/how-do-i-deal-with-certificates-using-curl-while-trying-to-access-an-https-url) _to .bashrc_

    # fix CURL certificates path
    export CURL_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
   

Connect to astronomy camp data bucket:

     gcloud init
     sudo mkdir /mnt/astronomy_camp_bucket
     sudo chmod a+w /mnt/astronomy_camp_bucket/
     gcsfuse astronomy_camp_data /mnt/astronomy_camp_bucket/


note, this guide was originally published a gist: https://gist.github.com/douglase/cb04f76b62549f9de51348bc93e73631