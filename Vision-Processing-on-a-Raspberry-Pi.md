As of 2017, [grip](https://github.com/WPIRoboticsProjects/GRIP) provides an easy way to vision process on a co processor. There are many advantages to processing on a co processor rather than on the rio, but mainly:

### Speed
The roborio's processor is slow, and is already being used to control a robot. A co processor such as a Raspberry Pi can focus entirely on vision processing, which allows for a higher frame rate. 


This page will help anyone who wishes to vision process on a Raspberry Pi using openCV / grip. For this tutorial, I will assume that you are in possession of: 

* A Raspberry Pi, preferably a Raspberry Pi 3 (or whatever model is latest as of reading)

* A USB camera -- A Microsoft Lifecam HD 3000 will be used in this tutorial

* A computer with the grip GUI on it. Information for how to set this up can be found [here](https://github.com/WPIRoboticsProjects/GRIP)


