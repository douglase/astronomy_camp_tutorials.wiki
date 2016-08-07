
Configure a new instance with 

https://stharrold.github.io/20151208-ipynb-on-gce-from-chrome.html#fn:cat

setup remote to run Anaconda python:

    sudo apt-get update && sudo apt-get dist-upgrade
    sudo apt-get install bzip2
    wget http://repo.continuum.io/archive/Anaconda3-4.0.0-Linux-x86_64.sh
    bash Anaconda3-4.0.0-Linux-x86_64.sh 

create new private key (https://help.github.com/articles/generating-an-ssh-key/) to connect to the remote server from 
your local machine. 

start server on remote:

    jupyter notebook --port=8888  --no-browser --script 
    
on local:

    ssh -N -L localhost:8888:localhost:8888 user@ip_address

note, this guide was originally published a gist: https://gist.github.com/douglase/cb04f76b62549f9de51348bc93e73631