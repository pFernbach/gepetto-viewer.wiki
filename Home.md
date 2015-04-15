**Installation :**

_If you do not have the last version of the "gui" branch, from Jmirabel :_

- cd in hpp-corbaserver <p>
git remote add joseph https://github.com/jmirabel/hpp-corbaserver<p>
git fetch joseph<p>
git checkout -b gui joseph/gui<p>
git submodule update<p>
cd in build/<p>
make install<p>

-cd in gepetto-viewer<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer<p>
git fetch pFernbach<p>
git checkout -b gui pFernbach/joseph-gui<p>
cd build/<p>
make install<p>

-cd in gepetto-viewer-corba<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer-corba<p>
git fetch pFernbach<p>
git checkout -b gui pFernbach/joseph-gui<p>
cd build/<p>
make install<p>

- cd in hpp-gepetto-viewer <p>
git remote add pFernbach https://github.com/pFernbach/hpp-gepetto-viewer <p>
git fetch pFernbach<p>
git checkout -b gui pFernbach/master<p>
cd build/<p>
make install<p>

_If you already work on "gui" branch from jmirabel :_


-cd in gepetto-viewer<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer<p>
git pull pFernbach<p>
cd build/<p>
make install<p>

-cd in gepetto-viewer-corba<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer-corba<p>
git pull pFernbach<p>
cd build/<p>
make install<p>

- cd in hpp-gepetto-viewer <p>
git remote add pFernbach https://github.com/pFernbach/hpp-gepetto-viewer <p>
git pull pFernbach<p>
cd build/<p>
make install<p>

**Use it : **

In your python client, you have acces to two new methods from the class Viewer :  

displayRoadmap (nameRoadmap,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])
Display the roadmap created by problem.solve()
\param colorNode : the color of the sphere for the nodes
param radiusSphere : the radius of the node
param sizeAxis : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere
param colorEdge : the color of the edges
jointName : the link we want to display the configuration (by defaut, root link of the robot)
BE CAREFULL : in the .py file wich init the robot, you must define a valid tf_root (this is the displayed joint by default)
notes : the edges are always straight lines and doesn't represent the real path beetwen the configurations of the nodes