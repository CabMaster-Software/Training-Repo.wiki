# Importing Into CabMaster

## Importing From Scratch
Once you have cloned the initial files from GitHub, a new library will need to be created for each library.

A sample powershell script to do this is below : 


<details> <summary><b> CMLibraryCopy.ps1</b></summary>

```
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\ModelDoors.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\extras.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\modeldoors8.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Parts1.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Convertparts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\cm-cabinets\convert-juw01a.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Convert.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\PartsParts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\InteriorParts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Labour.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Extrusions.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Parts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Parts-s.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Rails.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Pulls.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\DOORS.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\DOORS7.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\PartsImport.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\PartsMulti.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\RobeImport.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\KickBoard.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Leg.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Interior.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Benchtops.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\Carcass.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\FarmerParts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets\SpecialImports.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Farmers.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Robes.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Parts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Sinks.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Cabinets.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-Design.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-FaceFrame\FFParts.qil" -Recurse -Force
Copy-Item -Path "PATH TO BLANK LIBRARY\Blank Library.qil" -Destination "PATH TO CM DIRECTORY\CM-FaceFrame\Frames.qil" -Recurse -Force
```

</details>

> 💡 note the folders must exist for this script to run correctly


You can achieve this by copying a blank library (qil) into the same structure as xml with the following differences:



<details> <summary><b> CabMaster:</b></summary>

Sublibraries are stored in xml in the following pattern:

./Library/Sublibraries/Sublibrary folder name/LibraryName/Libraryname.xml

e.g the parts library:

./Library/Sublibraries/CM-Cabinets/Parts/Parts.xml

When re-creating the libraries the library needs to be placed in the following pattern:

./Library/CM-Cabinets/Parts.Qil

</details>

<details> <summary><b> ShapeMaster:</b></summary>

Sublibraries are stored in xml in the following pattern:

./Library/System/SubLib/LibraryName/LibraryName.xml
e.g the SM-Flaps library:

Library/System/SubLib/SM-Flaps/SM-Flaps.xml

When re-creating the libraries the library needs to be placed in the following pattern:

Library/System/SubLib/SM-Flaps.qil
</details>

Once the blank libraries are in place an automation server script can be run to import the XML into each of the libraries, 

An example of such script is below:


<details> <summary><b> Cm-Cabinets Import.qas</b></summary>

```
1QCM-Cabinets\extras|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\extras\extras.xml;
1QCM-Cabinets\ModelDoors|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\ModelDoors\ModelDoors.xml;
1QCM-Cabinets\modeldoors8|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\modeldoors8\modeldoors8.xml;
1QCM-Cabinets\Parts1|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Parts1\Parts1.xml;
1QCM-Cabinets\Convertparts|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Convertparts\Convertparts.xml;
1QCM-Cabinets\Convert-JUW01a|__YourRepoPathHere__\Library\sublibraries\cm-cabinets\Convert-JUW01a\convert-juw01a.xml
1QCM-Cabinets\Convert|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Convert\Convert.xml;
1QCM-Cabinets\PartsParts|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\PartsParts\PartsParts.xml;
1QCM-Cabinets\InteriorParts|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\InteriorParts\InteriorParts.xml;
1QCM-Cabinets\Labour|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Labour\Labour.xml;
1QCM-Cabinets\Extrusions|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Extrusions\Extrusions.xml;
1QCM-Cabinets\Parts|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Parts\Parts.xml;
1QCM-Cabinets\Parts-S|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Parts-s\Parts-s.xml;
1QCM-Cabinets\Rails|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Rails\Rails.xml;
1QCM-Cabinets\Pulls|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Pulls\Pulls.xml;
1QCM-Cabinets\DOORS|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\DOORS\DOORS.xml;
1QCM-Cabinets\DOORS7|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\DOORS7\DOORS7.xml;
1QCM-Cabinets\PartsImport|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\PartsImport\PartsImport.xml;
1QCM-Cabinets\PartsMulti|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\PartsMulti\PartsMulti.xml;
1QCM-Cabinets\RobeImport|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\RobeImport\RobeImport.xml;
1QCM-Cabinets\KickBoard|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\KickBoard\KickBoard.xml;
1QCM-Cabinets\Leg|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Leg\Leg.xml;
1QCM-Cabinets\Interior|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Interior\Interior.xml;
1QCM-Cabinets\Benchtops|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Benchtops\Benchtops.xml;
1QCM-Cabinets\Carcass|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\Carcass\Carcass.xml;
1QCM-Cabinets\FarmerParts|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\FarmerParts\FarmerParts.xml;
1QCM-Cabinets\SpecialImports|__YourRepoPathHere__\Library\SubLibraries\CM-Cabinets\SpecialImports\SpecialImports.xml;
1QCM-Farmers|__YourRepoPathHere__\Library\CM-Farmers\CM-Farmers.xml;
1QCM-Robes|__YourRepoPathHere__\Library\CM-Robes\CM-Robes.xml;
1QCM-Parts|__YourRepoPathHere__\Library\CM-Parts\CM-Parts.xml;
1QCM-Sinks|__YourRepoPathHere__\Library\CM-Sinks\CM-Sinks.xml;
1QCM-Cabinets|__YourRepoPathHere__\Library\CM-Cabinets\CM-Cabinets.xml;
1QCM-FaceFrame\FFParts|__YourRepoPathHere__\Library\SubLibraries\FaceFrame\FFParts\FFParts.xml;
1QCM-FaceFrame\Frames|__YourRepoPathHere__\Library\SubLibraries\FaceFrame\Frames\Frames.xml;
```

</details>



## Importing into an existing setup

When importing into an existing setup, follow the steps above. If no answers, sections or cabinets were deleted you can skip the step of creating blank qils, however if there were deletions it is important to start with blank libraries as the QAS scripts only support merging.

