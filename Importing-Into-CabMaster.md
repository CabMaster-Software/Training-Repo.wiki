# Importing Into CabMaster

## Importing From Scratch
Once you have cloned the initial files from GitHub, a new library will need to be created for each library.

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
e.g the parts library:

Library/System/SubLib/SM-Flaps/SM-Flaps.xml

When re-creating the libraries the library needs to be placed in the following pattern:

Library/System/SubLib/SM-Flaps.qil
</details>



## Importing into an existing setup

