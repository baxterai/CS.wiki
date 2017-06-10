Usage Instructions
=================================

* Install all necessary [[Dependencies]] for OpenCS
* Download and extract the OpenCS binary for your platform (Linux / Windows) (or alternatively, download the OpenCS source and compile your own executable)
* Place all ASCII files from the OpenCS "visualisation dependencies" folder (including the OpenCS rules.xml file if existent) in your working folder (e.g. folder containing OpenCS.exe)
* Execute the program based upon the command line requirements

Usage Example(s)
=================================

The OpenCS "examples" archive contains prominent examples of OpenCS usage (along with respective input files);

* [OpenCSexampleInput.zip](https://sourceforge.net/projects/opencs/files/examples/OpenCSexampleInput.zip) - OpenCS Examples

e.g.

	./OpenCS.exe -file OLC.c -function main -enablefunctions -oldr codeStructureNet.ldr -osvg codeStructureNet.svg -oppm codeStructureNet.ppm

Formal Usage 
=================================

    Usage:  OpenCS.exe [options]

	where options are any of the following

	-oldr [string]          : code structure display .ldr output filename (def: codeStructureNet.ldr)
	-osvg [string]          : code structure display .svg output filename (def: codeStructureNet.svg)
	-oppm [string]          : code structure display .ppm output filename (def: codeStructureNet.ppm)
	-ohtml [string]         : code structure display .html output filename (def: codeStructureNet.html) (use single file, else HTML file names are auto generated on a per C file basis)
	-oall [string]          : code structure display .svg/.ldr/.ppm default generic output filename (def: codeStructureNet)
	-file [string]          : top level source file name (eg, main.c) [compulsory]
	-function [string]      : top level function name referenced within file {recommended: not defined in file, declared within include h file} (eg, x for int x()) [compulsory]
	-notshow                : do not display output in opengl
	-width [int]            : raster graphics width in pixels (def: 1600)
	-height [int]           : raster graphics height in pixels (def: 1000)
	-enablefunctions        : output function connectivity on top of file connectivity
	-disablefileconnections : disable output of file connections
	-mode [int]             : mode (1: execution flow, 2: data flow, 3: filter code based upon preprocessor definitions) (def: 1)
	-trace                  : trace a function's usage upwards
	-tracefunction [string] : bottom level function name to trace upwards (eg, y for int y())
	-html                   : generate html documentation (user must specify tracefunction, else will document all functions)
	#ifdef CS_GENERATE_CPP_CLASSES
	-generateoo             : generate object oriented C++ code (must specify outputfolder else input files will be overwritten)
	#endif
	#ifdef CS_GENERATE_CONST_FUNCTION_ARGUMENTS
	-generateconst          : generate const function arguments code (must specify outputfolder else input files will be overwritten)"
	#endif

	-inputfolder [string]   : input directory name for input files (def: same as exe)
	-exefolder [string]     : exe directory name for executables; OpenCS.exe (def: same as exe)
	-outputfolder [string]  : output directory name for temporary and output files (def: same as exe)

	-version                : print version

	The program generates vector graphics based upon code structure of a given function in the C/C++ source directory.

Limitations
=================================

CS has a number of known limitations at present:

* CS is designed for non-object oriented C (it does not support C++ classes)
* all .c and .h files that wish to be parsed/added to tree must be contained in the same directory
* if the CS program does not stop, there might be loops in the include file structure (eg a.c includes b.c, b.c includes a.c)
* CS supports c/c++ style commenting
* function definitions in .c files must not have leading white space, and should be contained on a single line
* function definitions in .c files must end with a } without any leading white space
* function declarations for functions that wish to be parsed/added to tree must be contained in .h files, can have preceding white space, but must be contained on a single line
* CS does not support relative paths in #include
* CS requires include/header files that wish to be parsed/added to tree to be delimited with " " rather than < >
* CS requires a single space between #include and "this.h"
* CS may produce large SVG files (Eg when functions are enabled via enablefunctions) which must be viewed with a viewer capable of dynamic zoom, eg, inkscape
* CS is not designed to operate with function pointers (and object orientated code)
* the first include file in the top level source file (eg PROJECTmain.c) must declare the top level function name (eg main)
* make sure the temp folder is clear of all output files (ie svg/html files of the same name as expected output files)
* function contents cannot include a reference to themselves in comments (required for HTML generation function reference list and generateoo)
* function contents cannot include a reference to themselves in cout statements (e.g. cout << "dothis()")
* function contents cannot include a reference to their name in cout statements followed by an equals sign, unless it is referenced at the start of the comment (e.g. cout << "generateHTMLdocumentationMode = " ...)
* CS does not support 2 identical function declarations (with identical arguments) for a single function in a header file (separated by preprocessor definitions)
* CS does not support 2 function declarations with different arguments for a single function in a header file (separated by preprocessor defintions)
* CS does not support overloaded functions with the same number of arguments (required for precise referencing)
	
