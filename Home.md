# Welcome to the sidecutters wiki!
## free CAD software 
_"The millimetre you see is the millimetre you get"_

![Screenshot](https://github.com/Geert-Jan77/sidecutters/blob/main/doc/pica10b.png)

![Screenshot](https://github.com/Geert-Jan77/sidecutters/blob/main/doc/pica11d.png)

# Side Cutters 
CAD Software
                                                                                                                                                   
**Free CAD Software**

*The millimetre you see is the millimetre you get*                                     
                                                                                                                                                             
## Aim
This software should be free. The aim of this project is to create a multi platform app while starting from a windows platform.
It should create electrical drawings automatically and export them as bookmarked portable datafile (pdf). We only use SI units for the drawings. Even the fontheight will be given in millimetre instead of points (1/72 inch).

## How?
The software is licensed GPL/LGPL version 2. The Compiler is gcc, not Microsoft Visual Studio and the project is written in C, not in C#. 
If Windows operating system functionality is used, we import the operating system's dynamical linked library. Windows forms will not be used, we create our own forms instead. This project will have no dependencies.

The software is licensed GPL/LGPL version 2. The Compiler is gcc 11.2.0, not Microsoft Visual Studio and the project is written in C, not in C#. 
Windows operating system functionality is never used, and the application is not on the Windows API but the GTK 3 API. Even the GTK 3 backbone will barely be used, and the focus is on the Cairo drawing surface. This project will have no build system other than a simple *batch* or *bash* file. Its only dependency will be GTK 3. 

## A table
The user of the program will select components and edit the connections between them. This is done in a **table** 
He will press the *Generate* button with the *Side Cutter* icon and all the drawing's pages are generated automatically.

## I want this software!

Then maybe you should help program it. Start by compiling the source on your pc. Read the *doc* folder on how to compile.
It's not ready yet, but you should compile it contribute to the project. Read the *doc* folder on how to compile for MacOS or MS Windows.


***

# Milestones

| Date             	| Tag          | Milestone Achieved          	                                                                                   |
|------------------	|--------------|-----------------------------------------------------------------------------------------------------------------|
| 27 November 2021 	|              | Birthday of Side Cutters, Free CAD software                                                                     |
| 2 December 2021   |              | Project Defined                                                                                                 | 
| 12 December 2021 	|              | Documentation: How to Compile                                                                                   |
| 16 December 2021 	| Milestone-4  | Functional on MacOS and windows: Pdf export * buttons * tooltips * local folders * program icon	* open github website with default browser |
| 23 December 2022  | Milestone-5  | The windows Taskbar is excluded from Side Cutters window                                                        |
| 27 December 2022  | Milestone-6  | Display calibration is available for all known monitor sizes *doc/Display.md*                                   |

# Roadmap

|Date               | Tag          | Functionality                                                                                                   |
|-----------------  |--------------|---------------------------------------------------------------------------------------------------------------  |
| 7 March 2022      | v1.1         | Draw all defined objects on display *doc/Drawobjects.md*                                                        |
| 14 March 2022     | Milestone-7  | Show the Graphical user interface scaled on all known monitor sizes, menu and tooltips use the same font        |
| 21 March 2022     | v1.2         | Draw all objects on Pdf surface                                                                                 |
| 7 April 2022      | v1.3         | Import Dxf drawing                                                                                              |
| 14 April 2022     | Milestone-8  | Define Scp Project file *doc/Projectfile.md* with sections device list, connection table, pages                 |
| 21 April 2022     | v1.4         | Add drawing templates for all defined rail-mounted electric devices *doc/Drawdevices.md*                        |
| 7 May 2022        | Milestone-9  | Create *Side Cutters Project* - device list                                                                     |
| 21 May 2022       | Milestone-10 | Create *Side Cutters Project* - device connect table                                                            |
| 4 Jun 2022        |              | Define a donation request *doc/Amazing-tips-to-ask-for-donations.md* without loss of functionality in the free software |
| 5 Jun 2022        | v1.5         | Create *Side Cutters Project* - auto-generate electrical drawing by pressing the *Side Cutters* button          | 


***


## Version

A version is defined as 
`va.b` 

where a is the OS supported 
1. {MS windows x64, MacOS} 
2. {MS windows x64, MacOS, Ubuntu} 
3. {MS windows x64, MacOS, Ubuntu, Solaris}
4. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD}
5. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD}
6. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD, OpenBSD}
7. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD, OpenBSD, HP-UX}
8. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD, OpenBSD, HP-UX, Tru64 UNIX (formerly DEC OSF1)}
9. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD, OpenBSD, HP-UX, Tru64 UNIX (formerly DEC OSF1), Irix}
10. {MS windows x64, MacOS, Ubuntu, Solaris, FreeBSD, NetBSD, OpenBSD, HP-UX, Tru64 UNIX (formerly DEC OSF1), Irix, AIX}

where b is the functionality that is tested OKAY on all operating systems defined in a
1. Draw all defined objects on display *doc/Drawobjects.md*         
2. Draw all objects on Pdf surface      
3. Import Dxf drawing
4. Add drawing templates for all defined rail-mounted electric devices *doc/Drawdevices.md*              
5. Create *Side Cutters Project* - auto-generate electrical drawing by pressing the *Side Cutters* button  