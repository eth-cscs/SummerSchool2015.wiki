You have been given a course account with a username of the form courseXX (for some number XX) and
a password. The account is already active and will be valid until the end of the summer school.

## List of student accounts
| Username | FamilyName |
| ---- | ----- |
| course47 | Aguilar | Leonel |
| course58 | Alejandre_Urzua_Torres | Carolina |
| course48 | Banerji | Ranajoy |
| course31 | Beczek | Barna |
| course56 | Brickel | Sebastian |
| course43 | Christen | Patrik |
| course50 | Churakov | Sergey |
| course39 | Di_Stasio | Luca |
| course38 | Economides | Athena |
| course55 | Eftekhari | Aryan |
| course60 | Fuchs | Roman |
| course41 | Grosheintz-Laval | Luc |
| course36 | Jansen | Gunnar |
| course45 | Kalavsky | Peter |
| course40 | Kulakova | Lina |
| course44 | Osterried | Katherine |
| course57 | Proppe | Jonny |
| course53 | Raimondi | Simone |
| course35 | Reza | Sohrabi |
| course32 | Ruedisuehli | Stefan |
| course46 | Sager | Korbinian |
| course34 | Sanjeevi | Sathish |
| course52 | Simpson | Toby |
| course49 | Stein | Christopher |
| course42 | Stenke | Andrea |
| course33 | Treccani | Adrien |
| course51 | Vaucher | Alain |
| course54 | Vecchi | Edoardo |
| course37 | Wittor | Denis |
| course59 | Zolfaghari | Hadi |

##  Step1: the login node - Ela

In order to gain access to CSCS systems, you need to first access our front-end machine Ela which is
accessible as:

`ssh -Y courseXX@ela.cscs.ch`

## Step2: the supercomputer front end nodes - [Piz Daint](http://www.cscs.ch/computers/piz_daint_piz_dora/index.html)

The machine that we will use for the course is called Piz Daint. Piz Daint consists of the main supercomputer and a
set of front-end nodes which you would typically access for compilation, batch job submission, file
transfers and use of performance/debugging/visualisation tools. To keep it simple, we wish to avoid the need to use batch submission scripts and therefore we need to access the internal login nodes of Piz Daint directly. The internal nodes are named as daint01, daint02 and daint03 and you can access these **from ela** as:

`ssh -Y daintNN`

where NN is one of 01, 02 or 03.

## Step3: Programming Environment on Piz Daint

### Compilation Environment

In order to compile codes, you will need to select a programming environment for a specific compiler.
4 compilers are available on PizDaint: the Cray, Intel, Gnu and Pgi compilers. 
These compilers are loaded using the modulefiles as shown in the following table.

* Cray: module load `PrgEnv-cray`
* Pgi: module load `PrgEnv-pgi`
* Intel: module load `PrgEnv-intel`
* Gnu: module load `PrgEnv-gnu`

The compiler programming environments on the Cray XC30 provides convenient wrappers that you
can use for compilation, and these wrappers ensure that any libraries and header files that you have
loaded through the module command are included or linked automatically.

* The wrapper command for Fortran codes is `ftn`
* The wrapper command for C codes is `cc`
* The wrapper command for C++ codes is `CC`

You just need to use these wrappers and they will take care of adding the include paths and linking
the libraries. You will just need to compile an executable from a single source file as in this example for a Fortran code:

* `ftn -O2 mpiexercise1.f90 -o myexe1`

### Adapting the environment to your needs
You may need to load additional modules, and then the wrappers will again take care of
adding the correct paths.

CSCS uses the module command to setup the programming environment:
* `module list`: list of your currently loaded modulefiles. 
* `module avail`: list of the available modulefiles that you can load.  
* `module load <modulename>`: load a module file into your programming environment, for instance:
    * `module load netcdf`

For a simple description of what a module provides use `module help <modulename>`