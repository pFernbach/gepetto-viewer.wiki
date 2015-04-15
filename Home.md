**Installation :**

_If you do not have the last version of the "gui" branch, from Jmirabel :_

- cd in hpp-corbaserver
git remote add joseph https://github.com/jmirabel/hpp-corbaserver
git fetch joseph
git checkout -b gui joseph/gui
git submodule update
cd in build/
make install

-cd in gepetto-viewer
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer
git fetch pFernbach
git checkout -b gui pFernbach/joseph-gui
cd build/
make install

-cd in gepetto-viewer-corba
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer-corba
git fetch pFernbach
git checkout -b gui pFernbach/joseph-gui
cd build/
make install

- cd in hpp-gepetto-viewer 
git remote add pFernbach https://github.com/pFernbach/hpp-gepetto-viewer 
git fetch pFernbach
git checkout -b gui pFernbach/master
cd build/
make install