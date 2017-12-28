1. Missing many tools
 
sudo apt install dos2unix
sudo apt install tree
sudo apt install vim



2. Verdi issue
/pkg/tools/synopsys/verdi/K-2015.09-SP1-1/platform/LINUXAMD64/bin/Novas: error while loading shared libraries: libjpeg.so.62: cannot open shared object file: No such file or directory

Step 1: sudo apt-get upgrade
Step 2: sudo apt-get install libjpeg62-dev


3.
ubuntu 15.10安装synopsys EDA工具，例如vcs，在输入vcs后，显示/bin/sh illegal option -h
解决办法：
sudo rm -f /bin/sh
sudo ln -s /bin/bash /bin/sh
