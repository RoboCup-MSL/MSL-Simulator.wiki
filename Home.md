# Introduction

The MSL Simulator is a joint effort of multiple active teams in the MSL in building a simulator tailored for the RoboCup MSL league. The first efforts in running simulated versions of MSL matches between different teams were made in the MSL Workshop 2016 (Kassel, Germany) and a thorough discussion on the requirements and technologies to use was continued in the MSL Workshop 2017 (Eindhoven, Netherlands).

Here's a summary of the most important conclusions:

* **Simulator Server**
  * An annual MSL Simulation League is already being organized in China, which uses the open-source NuBot Team simulator (simmatch, a.k.a. GroSim = Gazebo + ROS). 
  * A member of the NuBot team was present during the workshop and on the presented this simulator during the workshop presentation session.
  * The general feeling of the other teams was that the Gazebo was the preferred simulation engine to use, but would like to drop the ROS dependency. So, the GroSim has been selected as a baseline starting point for the MSL Simulator. The idea is to strip ROS out of their simulator.
  * Additionally, the ball possession and scrum broker algorithms must be enhanced with respect to the current GroSim approach.
  * Because this is a bigger project and we will deviate quite a bit from the GroSim, instead of forking we decided to copy the simulator code and include it in a subfolder of this project.
* **Sync/Realtime Simulation**
  * A realtime simulation is the simplest one to develop - server sends the groundtruth to the client and the client replies with their outputs as fast as they can.
  * A sync'ed simulation essentially pauses simulation waiting for the client to respond
  * Sync'ed simulations would enable 2 nice features:
    * Remote simulations (minimizes connection delay impact, otherwise the remote team is always in disadvantage)
    * Speed-up simulation (a simulated match could potentially take less time than real matches)
  * Most teams are using system time internally in their agents. This makes it impossible to take advantage of speed-up simulation.
  * We settled that for now, we are not yet interested in remote and speed-up simulations, so we defined to have a real-time simulator working first.
* **Interface Layer**
  * Server communicates with clients
  * There are multiple types of clients (Team Client - 2 max, Referee Client - 1 max, Visualization Client - infinite)
* **Communication Channel**
* **Sim Referee**


# Task Distribution



# Useful Links

* **[simatch](https://github.com/nubot-nudt/simatch)** - Original NuBot simulator
* **[simatch-docker](https://github.com/dortmans/simatch-docker)**- Dockerized version - ready to use, no need for environment configuration
* **[gazebo_visual](https://github.com/nubot-nudt/gazebo_visual)** - Pure simulator without other components such as auto_referee
* **[single_nubot_gazebo](https://github.com/nubot-nudt/single_nubot_gazebo)** - Includes a simple demo of the simulator