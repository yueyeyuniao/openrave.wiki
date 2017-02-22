Welcome to the openrave wiki!


Need to transfer .urdf to .dae firstly using rosrun collada_urdf urdf_to_collada r2.urdf r2.dae. 

Then create .xml file used by openravepy in python code.

openrave is for creating the robot model, it can solve forward kinematic equations and show the robots; 

trajopt is for setting target position, cost function and constrains, it can formulate the equations and build the math model; usually in "costs" :"params": {"coeffs" : [num]}, num can be in range(0,10). if num = 0, it will not affect the cost function, if num small, this joint reguires big change, it num large, this joint requires small change.

gurobi is for solving the math problems created by trajopt, it can offer lots of IK solutions. 

