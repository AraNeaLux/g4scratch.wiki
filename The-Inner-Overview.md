# A (Brief) File-By-File Explanation

## basic.c
This is the crux of our simulation. It contains the main program, which holds the Run Manager. The Run Manager handles the other classes, the most important of which are the Detector Construction, the Physics List, and the Particle Generator. In our case, it also handles the Run, Event, and Stepping Actions, as well as the GDML Parser and our OutputManager. basic.c determines how many events to run.

## MyDetectorConstruction.h
Not currently used, creates a 10x10x10cm World volume of air and a 5x5x5cm Target volume of Lead at the origin. 

## MyDetectorConstructionGDML.h
Uses the GDML Parser and GDML file to create the world and daughter volumes, attempts to set the max step size, and retrieves sensitive detectors.

## simplegeometry.c
A ROOT file which generates the world setup and saves it to a GDML file. 

## readGDML.c
A ROOT file which reads simplegeometry.gdml

## MyPhysicsList.h
Not currently used in favor of the QGSP_BERT physics list, uses constructors G4EmStandardPhysics_option4(), G4DecayPhysics(), G4HadronElasticPhysicsXS(), and creates a step limiting process. 

## MyStepMax.h
Code for a step limiting process. Checks if the particle should have the process, then applies the limit.

## MyPrimaryGeneratorAction.h
Has two options, to create a single particle with momentum, or an all-direction gamma source at the origin. 

## MyRunManager.h, MyRunManager.cxx
Contains RunManager, RunAction, EventAction, and Stepping Action

### RunManager
Output tree is managed here

### RunAction

### EventAction
Currently only used to retrieve primary vertex position

### SteppingAction
Retrieves most of the data
- particle name
- event number
- track number
- step number
- Kinetic Energy
- Total energy deposited along step
- Process
- Position 
- Randomly shifted position (for edep measurements)

## MyOutputManager.h, MyOutputManager.cxx
Contains our command to fill the tree  
Branches:
- EventID (int)
- TrackID (int)
- StepNum (int)
- SubStepNum (int, currently not in use)
- ParticleName (std::string)
- Process (int)
  - 0: Transportation
  - 2: hIoni
  - 3: CoulombScat
  - 4: ionIoni
  - 5: hadElastic
  - 57005: not tracked
- ke (double)
- edep (double)
- x (double)
- xdep (double)
- y (double)
- z (double)
- postpos (TVector3)

## MyDrawGraph.c

## Not currently implemented
- MyHit.h
- MySensitiveDetector.h, MySensitiveDetector.cxx
- MyDrawHistFromTree.c
- createfile.C

