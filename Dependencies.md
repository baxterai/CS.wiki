Dependencies Introduction
=================================

The source for OpenCS is written in ISO C++, some of which may require ISO/IEC 14882:2011 (C++11).

OpenCS requires the following software listed below to be pre-installed (for OpenGL rendering).

For the installation of optional dependencies please see the [[Files]] wiki page.


OpenCS Execution Dependencies Installation
=================================

Install External Package - Freeglut
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install freeglut3 OR;
	sudo dpkg -i freeglut3_2.8.1-1_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install freeglut3 OR;
	sudo dpkg -i freeglut3_2.8.1-2_amd64.deb

	(Linux Ubuntu 20.04 Only)
	sudo apt-get install freeglut3 OR;
	sudo dpkg -i freeglut3_2.8.1-3_amd64.deb
	 
 	(Linux EL5 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.4.0-7.1.el5.x86_64.rpm
	
	(Linux EL6 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.6.0-1.el6.x86_64.rpm

	(Linux EL7 Only)
	yum install freeglut OR;
	rpm -i freeglut-2.8.1-3.el7.x86_64.rpm	
	
	(Windows XP Only)
	unzip freeglut 2.4.0 (compiled).zip
	copy freeglut.dll from freeglut 2.4.0 (compiled).zip to c:\Windows\System32

	(Windows 7/8 x86_64 Only)
	unzip freeglut 2.6.0 (compiled).zip
	copy freeglut.dll from freeglut 2.6.0 (compiled) - 32bit.zip to: C:\WINDOWS\SysWOW64 
	[or System32]
	
	(Windows 10 x86_64 Only)
	unzip freeglut 2.8.1 (compiled).zip
	copy freeglut.dll from freeglut 2.8.1 (compiled) - 32bit.zip to: C:\WINDOWS\SysWOW64 [or System32]

	Freeglut may be downloaded via;

	* (Linux) distribution repository
	* (Windows)
		Install Visual C++ 2010 (download VS2010Express1.iso from Microsoft.com)
		download freeglut-2.8.1.tar.gz from https://sourceforge.net/projects/freeglut/files/freeglut/2.8.1/
		open freeglut-2.8.1/VisualStudio/2010/freeglut.vcxproj
		change to 'Release'
		Build Solution
		extract files from freeglut-2.8.1\VisualStudio\lib\x86 folder;
			copy freeglut.dll to freeglut 2.8.1 (compiled) - 32bit\System32
			copy freeglut.lib to freeglut 2.8.1 (compiled) - 32bit\lib
		extract files from freeglut-2.6.0/Include/GL
			Copy 4 files to freeglut 2.8.1 (compiled) - 32bit\include\GL

OpenCS Development Dependencies Installation
=================================

Install External Package - Freeglut development libraries
--------------------------------------

	(Linux Ubuntu 14.04 Only)
	sudo apt-get install freeglut3-dev OR;
	sudo dpkg -i freeglut3-dev_2.8.1-1_amd64.deb

	(Linux Ubuntu 16.04 Only)
	sudo apt-get install freeglut3-dev OR;
	sudo dpkg -i freeglut3-dev_2.8.1-2_amd64.deb

	(Linux Ubuntu 20.04 Only)
	sudo apt-get install freeglut3-dev OR;
	sudo dpkg -i freeglut3-dev_2.8.1-3_amd64.deb
		
	(Linux EL5 Only)
	yum install freeglut-devel OR;
	rpm - i freeglut-devel-2.4.0-7.1.el5.x86_64.rpm

	(Linux EL6 Only)
	yum install freeglut-devel OR;
	rpm -i freeglut-devel-2.6.0-1.el6.x86_64.rpm

	(Linux EL7 Only)
	yum install freeglut-devel OR;
	rpm -i freeglut-devel-2.8.1-3.el7.x86_64.rpm
 
	(Windows XP Only);
	unpack source code freeglut 2.4.0 (compiled).zip
	copy freeglut.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files\Microsoft Visual Studio 9.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files\Microsoft Visual Studio 9.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\system32\

	(Windows 7/8 x86_64 Only);
	unpack source code freeglut 2.6.0 (compiled) - 32bit.zip
	copy freeglut.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\SysWOW64 [or System32]

	(Windows 10 x86_64 Only);
	unpack source code freeglut 2.8.1 (compiled) - 32bit.zip
	copy freeglut.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\ (note: you'll have to create the GL folder)
	copy freeglut_ext.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut_std.h to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\include\GL\
	copy freeglut.lib to: C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\lib\
	copy freeglut.dll to: C:\WINDOWS\SysWOW64 [or System32]
 
Freeglut may be downloaded via;

* (Linux) distribution repository
* (Windows)
	Install Visual C++ 2010 (download VS2010Express1.iso from Microsoft.com)
	download freeglut-2.8.1.tar.gz from https://sourceforge.net/projects/freeglut/files/freeglut/2.8.1/
	open freeglut-2.8.1/VisualStudio/2010/freeglut.vcxproj
	change to 'Release'
	Build Solution
	extract files from freeglut-2.8.1\VisualStudio\lib\x86 folder;
		copy freeglut.dll to freeglut 2.8.1 (compiled) - 32bit\System32
		copy freeglut.lib to freeglut 2.8.1 (compiled) - 32bit\lib
	extract files from freeglut-2.6.0/Include/GL
		Copy 4 files to freeglut 2.8.1 (compiled) - 32bit\include\GL
	

OpenCS Compilation
=================================

Compile OpenCS.exe

	(Linux Only)
	open SHAREDglobalDefs.hpp,
		ensure #define LINUX is added
		ensure only #define COMPILE_OPEN_CS is uncommented
	copy makefile.OpenCS makefile
	./clear.bat (rm *.o)
	make

	(Windows Only)
	open SHAREDglobalDefs.hpp
		ensure #define LINUX is commented out
		ensure only #define COMPILE_OPEN_CS is uncommented
	Open CS.sln
	Build All

*Important preprocessor definitions to consider before compilation;*

	#define LINUX	 
