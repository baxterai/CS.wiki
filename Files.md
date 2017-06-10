OpenCS Files
==========

Licensing
---------

This source code for OpenCS has been released by BAI (http://www.baxterai.com) under the GNU Affero General Public License v3. The use of intermediary programs or interfaces including file i/o is considered remote network interaction. This does not imply such arrangements do not constitute derivative works.

See the [[License]] wiki page for further information on OpenCS licensing including the Contributor License Agreement.


Dependencies
---------

OpenCS requires a number of dependencies, and their installation instructions are provided on the [[Dependencies]] wiki page. Optional dependencies for OpenCS are listed below;

**Visualisation dependencies** (i.e for OpenGL / vector graphics rendering) can be found here;

* [OpenCSvisualisationDependencies.zip](https://sourceforge.net/projects/opencs/files/dependencies/OpenCSvisualisationDependencies.zip) - OpenCS visualisation dependencies

Visualisation dependency files should be placed in the OpenCS output folder, and referenced via the parameter -outputfolder (def: same as OpenCS exe folder). For example, "/home/systemusername/source/temp").


Source
---------
Source includes Linux makefiles, but for Windows compilation, see 'Microsoft Visual C++ Project Files' below.

* [https://github.com/baxterai/OpenCS](https://github.com/baxterai/OpenCS)
* [LICENSE.txt](https://github.com/baxterai/OpenCS/tree/master/CS/LICENSE.txt) - GNU Affero General Public License (version 3)


Microsoft Visual C++ Project Files
---------
Project files do not include source (which should be downloaded separately and extracted side by side with the project). Binaries require CSrules.xml from the corresponding source release to be placed in the input folder (e.g. folder containing OpenCS.exe).

* [OpenCS-19May2017-VC++2010Project.zip](https://sourceforge.net/projects/opencs/files/IDE/OpenCS-19May2017-VC++2010Project.zip) - OpenCS VC++ 2010 Project (19 May 2017)


Documentation
---------

* [CSSoftwareDocumentation-27July2015aDRAFT.pdf](https://sourceforge.net/projects/opencs/files/documentation/CSSoftwareDocumentation-27July2015aDRAFT.pdf) - CS Software Documentation DRAFT (27 July 2015)


Examples
---------

Examples of Usage for OpenCS can be found on the [[Examples]] wiki page. Example input can be found here;

* [OpenCSexampleInput.zip](https://sourceforge.net/projects/opencs/files/examples/OpenCSexampleInput.zip) - OpenCS Examples
