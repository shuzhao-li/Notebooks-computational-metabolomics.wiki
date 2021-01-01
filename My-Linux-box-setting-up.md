`For setting up software development environment on Mac OS, please refer to:`
`https://sourabhbajaj.com/mac-setup/`

***

[I was using Mint Linux 19.x; 20.x.]

shuzhao@X3:~$ sudo apt install build-essential git 

## Get a few editors

shuzhao@X3:~$ sudo apt install geany

Get .deb packages from

https://atom.io/

https://code.visualstudio.com/

shuzhao@X3:~/Downloads$ sudo apt install ./atom-amd64.deb

shuzhao@X3:~/Downloads$ sudo apt install ./code_1.38.0-1567547996_amd64.deb

A writing/publishing tool: 
sudo apt install pandoc


## Python3 dev environment
sudo apt install python3-dev python3-venv

sudo apt install cookiecutter

	https://github.com/audreyr/cookiecutter-pypackage

**Virtual environment**

sudo pip3 install virtualenv

virtualenv env

source env/bin/activate

A few libraries used for mummichog, for example:

(env) $ pip install scipy matplotlib xlsxwriter

(env) $ pip install networkx==1.10

(env) $ deactivate


## R environment, XCMS and a few packages

Refer to:
https://cran.r-project.org/bin/linux/ubuntu/

How to use secure APT key is listed near bottom of the above page, `Ubuntu archives on CRAN are signed with the key of “Michael Rutter"`.

After R 4.0 is installed, other apt install packages can refer to my XCMS Docker file recipe:

https://github.com/shuzhao-li/docker-metabolomics/blob/main/R/xcms/Dockerfile

A few extra things are needed, e.g. libssl, as the Dockerfile builds on rocker and we are starting on Mint/Ubuntu here.


## MS data conversion using ThermoRawFileParser (preferred)

ThermoRawFileParser - https://github.com/compomics/ThermoRawFileParser 

It's using Mono on Linux to run .Net, but very small overhead.


## MS data conversion using MSconvert docker

https://hub.docker.com/r/chambm/pwiz-skyline-i-agree-to-the-vendor-licenses

~ 4GB required on disk, Linux


shuzhao@X3:~/bulk$ ls HILICpos_batch11/ > filelist11.txt

shuzhao@X3:~/bulk$ less filelist11.txt 

shuzhao@X3:~/bulk$ mv filelist11.txt HILICpos_batch11/

shuzhao@X3:~/bulk$ docker run -it --rm -e WINEDEBUG=-all -v //home/shuzhao/bulk/HILICpos_batch11:/data chambm/pwiz-skyline-i-agree-to-the-vendor-licenses wine msconvert -f /data/filelist11.txt


Compress to make files smaller

`
shuzhao@X3:~/bulk$ docker run -it --rm -e WINEDEBUG=-all -v //home/shuzhao/bulk/HILICpos_batch11:/data chambm/pwiz-skyline-i-agree-to-the-vendor-licenses wine msconvert -f /data/filelist11.txt -n --32
`

Add peakPicking

`
shuzhao@X3:~/bulk$ docker run -it --rm -e WINEDEBUG=-all -v //home/shuzhao/bulk/HILICpos_batch11:/data chambm/pwiz-skyline-i-agree-to-the-vendor-licenses wine msconvert -f /data/filelist11.txt -n --32 --filter "peakPicking vendor"
`

[File sizes down to 10~15% as centroid data]

**Of course MSconvert was written for MS Windows and easier to use there.**



--------------

## ongoing

