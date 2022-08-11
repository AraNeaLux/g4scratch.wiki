# basic.c
Holds our `main()` function! 

### Prints "hello" when called
Woo!

### G4GDMLParser
The main function creates a G4GDMLParser, which is able to read, write, and do other things with GDML files. In this case, we tell it to read [simplegeometry.gdml](https://github.com/AraNeaLux/g4scratch/wiki/simplegeometry.c)

### RunManager
Creates a [MyRunManager](https://github.com/AraNeaLux/g4scratch/wiki/MyRunManager.h). This uses three vital things: 
- [MyDetectorConstructionGDML](https://github.com/AraNeaLux/g4scratch/wiki/MyDetectorConstructionGDML.h)
- PhysicsList (varies)
- [MyPrimaryGeneratorAction](https://github.com/AraNeaLux/g4scratch/wiki/MyPrimaryGeneratorAction.h)  

There is another file, [MyDetectorConstruction](https://github.com/AraNeaLux/g4scratch/wiki/MyDetectorConstruction.h), which builds a geometry within Geant4, but it is deprecated.    

Typically, for the Physics List we will use [MyPhysicsList](https://github.com/AraNeaLux/g4scratch/wiki/MyPhysicsList.h), but we have also used FTFP_BERT and QBBC. 
  
We also introduce some other classes:
- MyRunAction
- MyEventAction
- MySteppingAction

These are all in the file [MyRunManager.cxx](https://github.com/AraNeaLux/g4scratch/wiki/MyRunManager.cxx). 

### Running the Simulation
The last thing the `main` function does is initialise the Run Manager, set the number of events, and delete the Run Manager after the simulation is complete.