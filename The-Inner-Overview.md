# A (Brief) File-By-File Explanation

## basic.c
This is the crux of our simulation. It contains the main program, which starts the Run Manager. The Run Manager handles the other classes, the most important of which are the Detector Construction, the Physics List, and the Particle Generator. In our case, it also handles the Run, Event, and Stepping Actions, as well as the GDML Parser and our OutputManager. basic.c determines how many events to run.

## compile.sh
A bash file which compiles the simulation.

## include/

### MyDetectorConstruction.h
Not currently used, creates a 10x10x10cm World volume of air and a 5x5x5cm Target volume of Lead at the origin. 

### MyDetectorConstructionGDML.h
Uses the GDML Parser and GDML file to create the world and daughter volumes, attempts to set the max step size, and retrieves sensitive detectors.

### MyHit.h
Creates a hit class with position, deposited energy, and detector number data. 

### MyOutputManager.h
Contains our command to fill the tree.  

### MyPhysicsList.h
Uses constructor G4EmStandardPhysics_option4(), with options to include G4DecayPhysics(), G4HadronElasticPhysicsXS(), and a step limiting process. 

### MyPrimaryGeneratorAction.h
Has two options, to create a single particle with momentum, or an all-direction gamma source at the origin. 

### MyRunManager.h
Contains MyRunManager, MyRunAction, MyEventAction, MySteppingAction, and MyTrackingAction.

### MySensitiveDetector.h
Creates a Sensitive Detector class.

### MyStepMax.h
Not currently used, Code for a step limiting process. Checks if the particle should have the process, then applies the limit.


## scripts/

### MyDrawGraph.c
A ROOT script with several functions to display Rutherford scattering plots.

### MyImpl.c
A ROOT script with several functions to display implantation plots.

### readGDML.c
A ROOT script which reads simplegeometry.gdml

### rutherfordsetup.c
A ROOT script which generates a Rutherford scattering setup and saves it to a GDML file (simplegeometry.gdml). 

### simplegeometry.c
A ROOT script which generates a simple implantation setup and saves it to a GDML file (simplegeometry.gdml).

## src/ 

### MyRunManager.cxx

#### RunManager
Output tree is managed here

#### RunAction

#### EventAction
Currently only used to retrieve primary vertex position.

#### SteppingAction
Retrieves most of the data given to the output manager.

### MyOutputManager.cxx
Branches:
- EventID (int)
- TrackID (int)
- StepNum (int)
- Volume (int)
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

### MySensitiveDetector.cxx
Uses a HitsCollection to collect data on each step

## Not currently implemented

- MyDrawHistFromTree.c
- createfile.C

