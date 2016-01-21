**Installation :**

**_If you do not have the last version of the "gui" branch, from Jmirabel :_**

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

**_If you already work on "gui" branch from jmirabel :_**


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

**Use it :**

In your python client, you have acces to two new methods from the class Viewer :  

`displayRoadmap (nameRoadmap,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])`<p>

Display the roadmap created by problem.solve()<p>
_colorNode_ : the color of the sphere for the nodes<p>
_radiusSphere_ : the radius of the node<p>
_sizeAxis_ : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere<p>
_colorEdge_ : the color of the edges<p>
_jointName_ : the link we want to display the configuration (by defaut, root link of the robot)<p>
_BE CAREFULL_ : in the .py file wich init the robot, you must define a valid tf_root (this is the displayed joint by default)<p>
_notes_ : the edges are always straight lines and doesn't represent the real path beetwen the configurations of the nodes<p>

`solveAndDisplay (nameRoadmap,numberIt,colorNode,radiusSphere,sizeAxis,colorEdge,[jointName])`<p>

Build the roadmap and diplay it during construction
(delete existing roadmap if problem already solved )<p>
_nameRoadmap_ : name of the new roadmap<p>
_numberIt_ : number of iteration beetwen to refresh of the roadmap<p>
_colorNode_ : the color of the sphere for the nodes<p>
_radiusSphere_ : the radius of the node<p>
_sizeAxis_ : size of axes (proportionnaly to the radius of the sphere) 0 = only sphere<p>
_colorEdge_ : the color of the edges<p>
_jointName_ : the link we want to display the configuration (by defaut, root link of the robot)<p>


**Exemple :**

This is the modified python script from the hpp tutorial : 

    from hpp.corbaserver.pr2 import Robot
    from hpp.corbaserver import ProblemSolver
    from hpp.gepetto import Viewer
    from hpp.gepetto import PathPlayer
    
    # define colors for the roadmap
    white=[1.0,1.0,1.0,1.0]
    green=[0.23,0.75,0.2,0.5]
    brown=[0.85,0.75,0.15,0.5]
    blue = [0.0, 0.0, 0.8, 1.0]
    grey = [0.7,0.7,0.7,1.0]
    red = [0.8,0.0,0.0,1.0]
    
    robot = Robot ('pr2')
    robot.setJointBounds ("base_joint_xy", [-4, -3, -5, -3])
    ps = ProblemSolver (robot)
    v = Viewer (ps)
    
    q_init = robot.getCurrentConfig ()
    q_goal = q_init [::]
    q_init [0:2] = [-3.2, -4]
    rank = robot.rankInConfiguration ['torso_lift_joint']
    q_init [rank] = 0.2
    v (q_init)
    
    q_goal [0:2] = [-3.2, -4]
    rank = robot.rankInConfiguration ['l_shoulder_lift_joint']
    q_goal [rank] = 0.5
    rank = robot.rankInConfiguration ['l_elbow_flex_joint']
    q_goal [rank] = -0.5
    rank = robot.rankInConfiguration ['r_shoulder_lift_joint']
    q_goal [rank] = 0.5
    rank = robot.rankInConfiguration ['r_elbow_flex_joint']
    q_goal [rank] = -0.5
    #r (q_goal)
    
    v.loadObstacleModel ("iai_maps", "kitchen_area", "kitchen")
    ps.setInitialConfig (q_init)
    ps.addGoalConfig (q_goal)
    
    #ps.selectPathPlanner("rrtConnect")
    
    ps.solve ()
    
    # display roadmap for the base of the robot (no specified joint)
    v.displayRoadmap("rmB",white,0.02,1,brown)
    # display the path found in the roadmap : 
    v.displayPathRoadmap("rmPath",0,red,0.03,1,red)
    # hide previous roadmap
    v.client.gui.removeFromGroup("rmB",v.sceneName)
    v.client.gui.removeFromGroup("rmPath",v.sceneName)
    
    #display roadmap for the tools :
    v.displayRoadmap("rmR",blue,0.02,1,green,'r_gripper_tool_joint')
    v.displayRoadmap("rmL",red,0.02,1,grey,'l_gripper_tool_joint')
        
    
    # alternative method : replace ps.solve() and v.displayRoadmap() with :
    # v.solveAndDisplay("rmR",2,blue,0.02,1,green,'r_gripper_tool_joint')
    # v.displayRoadmap("rmL",red,0.02,1,grey,'l_gripper_tool_joint')
    ################################################################
        
    pp = PathPlayer (robot.client, v)
    #display path
    pp (0)
    #display path with post-optimisation
    pp (1)
    

    # hide roadmap in the scene
    v.client.gui.removeFromGroup("rmL",v.sceneName)
    v.client.gui.removeFromGroup("rmR",v.sceneName)










