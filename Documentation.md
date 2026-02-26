## Update

sudo apt-mark hold linux-aws linux-headers-aws linux-image-aws redis-server redis-tools && sudo apt upgrade

Ran the above command - held upgrades that require reboot - ram consumption holding at 60%

Restored and tested cert bot

<img width="932" height="425" alt="image" src="https://github.com/user-attachments/assets/503e195c-4299-4da3-b342-cafa5e2dedcb" />


============
We will let Rom make some decisions, so here is some questions, optoins, and professional advice.

Short Term:  Functionality.  ANYTHING as long as it works.
Move this to a Small instance and we can confirm it is working and starting to queue tasks accordingly.
Investigations to confirm.

Question: Do you want us to Stop here, if it works?

Long Term:  There is a lot of junk on the server, spahetti code, stuff that isnt needed etc. 
Create a better solution to abstract hardware from Minimial Viable Set to solve the problem.

Question:  Would you want a cleaner solution that is more maintainable? 
Well documented, containerization, will allow people to make changes to the underlying OS that not adversely impact the containers.

Question: SEAT vs AllianceAuth?
As of right now the requirement is AA.  I have no opinion on either.  It seems like a business decision for Rom.  We will aim to sustain AA as of now.

----
Opinions:
If we can pull all the required data off the server, we should blow it away and recreate it, so that way there are no extraneous things installed that could cause problems later. -- We would clone the database as well.
I dont know if this server is used for anything beyond Corp Tasks.  If possible, we should pull non-required items off.
We do not have issues with space, but if needed, we could also see about offloading DB to a different service.  Running databases takes up computational space, so if it becomes an issue, we could see about offloading it elsewhere.
All changes to the server SHOULD be documented in a format that is easy to read, so that way future devs or even others can read and understand what someone did and where.  There is currently Nothing in place, and I started setting up some documentation as sort of a changelog of what tasks were done, order, and what for.


------------------------------


Notes by Dex

File contained in the following location sudo nano /etc/supervisor/conf.d/myauth.conf - acts as a restraint configuration file
for celery, which is a python based worker function which was configured to run on a server that has around 8gig of ram - reduced these worke>

Subsequently I strongly recommend we work towards a modernization of enviroment, dockerize and offload functions to free services.

Cloud Flare for Reverse Proxy functions (offload SSL responsiblity as it would appear cert bot is on here)

Add static files to edge nodes for instant responses

SEAT perhaps?

Dev tools deployed for performance monitoring (dont know a great deal about AWS to conclude as of yet)

Modernization of database? (Himo a better choice in that case)

# Landing Page Redev

Final solution in place for landing page, objective in this case was modernization - old landing page was jammed full of jquery trash which all needed to be set on fire, loaded all relevant images onto cloud flares edge network and deleted local image base - landing page is now officially entirely serverless - improved SEO on landing page including repairing favicon and preview image of taylor to live dangerously. Only modification required now is to repoint the URL to the new site and we should be golden. I have an archive of the old landing page which I have cloned from the server for storage requirements.

# Domain 

[taylrdev.socketkill.com](https://taylrdev.socketkill.com/)

Sub-Directory established for dev enviroment

All images loaded onto cloudflare edge network for API caching (something that can be improved upon as it appears caching is not engaged)

Edge endpoint established for usage - https://edge.socketkill.com/taylr/

Zero cost to functionality apart from following.

<img width="506" height="356" alt="image" src="https://github.com/user-attachments/assets/08ae12b4-deb4-4b17-989c-a4bb3dda64c3" />

Eliminated requirement for total storage of all images
Cert bot removal
Nginx functionality.

# Alliance Auth Documentation

By Will Francis


## Introduction

Implemenation of the Alliance Auth toolkit for Eve Online.  This is meant as a means to track information for players.

## Setup

This is meant to set up and establish a Docker version of the application.  It allows for more isloation.

### Information about OLD Install

The old install is using a baremetal desing which has most of things dispersed around the system.  We will want to make sure nginx is off, as well as other tooling is disabled
It is scattered around things from /var/www/auth to /opt/ and /home/ etc.  So, we need to clean up the System and make sure that the database is properly migrated over.

[TODO] list more information

### Installation of Docker

```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker
```

### PreSteps for AA-Docker

[TODO: Fill out]

## Tasks to Do



