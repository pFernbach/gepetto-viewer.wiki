**Installation :**

_If you do not have the last version of the "gui" branch, from Jmirabel :_

`- cd in hpp-corbaserver`

`git remote add joseph https://github.com/jmirabel/hpp-corbaserver`

`git fetch joseph`
`git checkout -b gui joseph/gui`
`git submodule update`
`cd in build/`
`make install`

`-cd in gepetto-viewer`
`git remote add pFernbach https://github.com/pFernbach/gepetto-viewer`
`git fetch pFernbach`
`git checkout -b gui pFernbach/joseph-gui`
`cd build/`
`make install`

`-cd in gepetto-viewer-corba`
`git remote add pFernbach https://github.com/pFernbach/gepetto-viewer-corba`
`git fetch pFernbach`
`git checkout -b gui pFernbach/joseph-gui`
`cd build/`
`make install`

`- cd in hpp-gepetto-viewer `
`git remote add pFernbach https://github.com/pFernbach/hpp-gepetto-viewer `
`git fetch pFernbach`
`git checkout -b gui pFernbach/master`
`cd build/`
`make install`

_If you already work on "gui" branch from jmirabel :_


`-cd in gepetto-viewer`
`git remote add pFernbach https://github.com/pFernbach/gepetto-viewer`
`git pull pFernbach`
`cd build/`
`make install`

`-cd in gepetto-viewer-corba`
`git remote add pFernbach https://github.com/pFernbach/gepetto-viewer-corba`
`git pull pFernbach`
`cd build/`
`make install`

`- cd in hpp-gepetto-viewer `
`git remote add pFernbach https://github.com/pFernbach/hpp-gepetto-viewer `
`git pull pFernbach`
`cd build/`
`make install`

**Use it : **

In your python client, you have acces to two new methods from the class Viewer :  

`displayRoadmap (nameRoadmap,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])`
`Display the roadmap created by problem.solve()`
`colorNode : the color of the sphere for the nodes`
`param radiusSphere : the radius of the node`
`param sizeAxis : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere`
`param colorEdge : the color of the edges`
`jointName : the link we want to display the configuration (by defaut, root link of the robot)`
`BE CAREFULL : in the .py file wich init the robot, you must define a valid tf_root (this is the displayed joint by default)`
`notes : the edges are always straight lines and doesn't represent the real path beetwen the configurations of the nodes`