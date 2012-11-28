    echo deb http://cran.rstudio.com/bin/linux/ubuntu precise/ > /etc/apt/sources.list.d/CRAN.list
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
    apt-get update 
    apt-get install -y git apt-get r-base-dev libcurl4-openssl-dev
    echo options(repos=c('CRAN',"http://cran.rstudio.com/")) >> /etc/R/Rprofile.site
    apt-get install python-software-properties
    add-apt-repository ppa:chris-lea/node.js
    apt-get update
    apt-get install nodejs npm
    npm -g install shiny-server