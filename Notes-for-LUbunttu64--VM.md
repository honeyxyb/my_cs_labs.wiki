1. Missing many tools
 
sudo apt install dos2unix
sudo apt install tree
sudo apt install vim



2. Verdi issue
/pkg/tools/synopsys/verdi/K-2015.09-SP1-1/platform/LINUXAMD64/bin/Novas: error while loading shared libraries: libjpeg.so.62: cannot open shared object file: No such file or directory

Step 1: sudo apt-get upgrade
Step2 : sudo apt-get install libjpeg62-dev


