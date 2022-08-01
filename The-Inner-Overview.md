# A (Brief) File-By-File Explanation

## basic.c
This is the crux of our simulation. It contains the main program, which holds the Run Manager. The Run Manager handles the other classes, the most important of which are the Detector Construction, the Physics List, and the Particle Generator. In our case, it also handles the Run, Event, and Stepping Actions, as well as the GDML Parser. basic.c determines how many events to run.

## MyDetectorConstruction.h
Not currently used, creates a 10x10x10cm World volume of air and a 5x5x5cm Target volume of Lead at the origin. 

## MyDetectorConstructionGDML.h
Uses the GDML Parser and GDML file to create the world and daughter volumes, attempts to set the max step size, and retrieves sensitive detectors.

## MyPhysicsList.h
Not currently used in favor of the QGSP_BERT physics list, uses constructors G4EmStandardPhysics_option4(), G4DecayPhysics(), G4HadronElasticPhysicsXS(), and creates a step limiting process. 

## MyPrimaryGeneratorAction.h

