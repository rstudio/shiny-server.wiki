
    echo deb http://cran.rstudio.com/bin/linux/ubuntu precise/ > /etc/apt/sources.list.d/CRAN.list
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
    apt-get update 
    apt-get install git
    apt-get install r-base-dev
    apt-get install libcurl4-openssl-dev
    apt-get install python-software-properties
    add-apt-repository ppa:chris-lea/node.js
    apt-get update
    apt-get install nodejs npm
    npm -g install shiny-server
