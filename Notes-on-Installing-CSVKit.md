http://peak.telecommunity.com/DevCenter/EasyInstall#mac-os-x-user-installation

vim ~/.pydistutils.cfg

[install]
install_lib = ~/Library/Python/$py_version_short/site-packages
install_scripts = ~/bin


mkdir -p Library/Python/2.7/site-packages
easy_install csvkit




vim ~/.bashrc
PATH=$PATH:~/bin/
export PATH

source .bashrc 

http://apple.stackexchange.com/questions/119711/why-mac-os-x-dont-source-bashrc