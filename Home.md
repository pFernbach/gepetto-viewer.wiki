**Installation :**

_If you do not have the last version of the "gui" branch, from Jmirabel :_

- cd in hpp-corbaserver <p>
git remote add joseph https://github.com/jmirabel/hpp-corbaserver<p>
git fetch joseph<p>
git checkout -b gui joseph/gui<p>
git submodule update<p>
cd in build/<p>
make install<p>

- cd in gepetto-viewer<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer<p>
git fetch pFernbach<p>
git checkout -b gui pFernbach/joseph-gui<p>
cd build/<p>
make install<p>

- cd in gepetto-viewer-corba<p>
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


- cd in gepetto-viewer<p>
git remote add pFernbach https://github.com/pFernbach/gepetto-viewer<p>
git pull pFernbach<p>
cd build/<p>
make install<p>

- cd in gepetto-viewer-corba<p>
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

'displayRoadmap (nameRoadmap,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])'<p>

Display the roadmap created by problem.solve()<p>
colorNode : the color of the sphere for the nodes<p>
param radiusSphere : the radius of the node<p>
param sizeAxis : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere<p>
param colorEdge : the color of the edges<p>
jointName : the link we want to display the configuration (by defaut, root link of the robot)<p>
BE CAREFULL : in the .py file wich init the robot, you must define a valid tf_root (this is the displayed joint by default)<p>
notes : the edges are always straight lines and doesn't represent the real path beetwen the configurations of the nodes<p>

'solveAndDisplay (nameRoadmap,numberIt,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])' <p>

Build the roadmap and diplay it during construction
(delete existing roadmap if problem already solved )<p>
nameRoadmap : name of the new roadmap<p>
numberIt : number of iteration beetwen to refresh of the roadmap<p>
(be careful, if numberIt is too low it can crash gepetto-viewer-server)
colorNode : the color of the sphere for the nodes<p>
radiusSphere : the radius of the node<p>
sizeAxis : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere<p>
colorEdge : the color of the edges<p>
joint : the link we want to display the configuration (by defaut, root link of the robot)<p>