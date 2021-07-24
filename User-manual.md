# Description

<p align="justify">Two methods have been implemented to enable the analysis of the programs. The first method is a graphical interface, which has been designed to meet the simplicity and intuitiveness of the user. The second way is the possibility to control the system through the console.  The console method is designed primarily for Linux users, which is most often controlled in this way, but the console interface can be run on a variety of platforms.</p>

## Graphical User Interface

Two options are created for the possibility of running the graphical user interface:
1.  Start the system by double-click on the JAR file.
2.  Start the system through the console using commands:
       1. **java -jar "Error detection system.jar" gui** or
       2. **java -jar "Error detection system.jar"**.

<p align="justify">When the GUI is launched, the language selection screen will appear. The system supports two languages, English and Slovak.</p>


<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/LanguageWindow.png" alt="Language selection screen" width="500"/>

_Language selection screen_

<p align="justify">On the following screen, the user selects whether to analyze a single source file or a directory containing multiple source files.</p>


<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/MainWindow.png" alt="Analysis selection screen" width="500"/>

_Analysis selection screen_


<p align="justify">After selecting one of the options, another screen corresponding to the category the user has selected will appear. Whether it is an analysis of one or multiple source codes, the user can, through the screen, select the path to the file or directory containing the source code. After selecting the source code or source code directory, the analysis can be started.</p>

<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/Analysis1Window.png" alt="Screens for selecting the path to source files" width="500"/>
<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/Analysis2Window.png" alt="Screens for selecting the path to source files" width="502"/>

_Screens for selecting the path to source files_

<p align="justify">When the analysis of one or more source codes is complete, an error screen is displayed where the user can select which source code they want to see the errors for. For the selected source code, all errors that have been identified for it are displayed and if a suboptimal variable usage error has been detected, the possible shared variables will also be displayed. The user can select any source code in which at least one error was found.</p>

<p align="justify">There is an icon at the top of the screen through which we can view the calculated statistics.</p>

<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/ErrorWindow.png" alt="Screen with identified errors" width="850"/>

_Screen with identified errors_

<p align="justify">The last screen is the error statistics screen, where the statistics are calculated. Also in this section, it is possible to view the errors for individual source codes, however in this case, only the summary statistics for the selected source code are displayed, these statistics for a single source code can be seen in the first table in the image below. The second table, which is located on that screen, lists all the errors that have been detected in the source codes. For each error, the total number of errors are listed along with their percentage in relation to the total number of errors. This data is found in the Frequency of errors column. The next column, Number of files, contains statistics on the number of source codes in which the error occurred, together with the percentage in relation to the number of files analyzed. The last piece of information that is shown on the screen is the average number of errors for the source code.</p>

<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/StatisticsWindow.png" alt="Statistics screen" width="850"/>

_Statistics screen_

## Console Interface

Starting the system with the console interface is only possible through the command:
* **java -jar "Error detection system.jar" console**

<p align="justify">The principle of operation of the console version is similar to the graphical version, except that after selecting the language, it is necessary to choose the option of analysis or exit the program, the image below. </p>

<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/AnalysisConsole.png" alt="Analysis screen" width="850"/>

_Analysis screen_

<p align="justify">After specifying the analysis option, the system prompts for the path to the file or directory with the source codes and after specifying the absolute path, the source code analysis starts, and this information is notified to the user via the console, the image below. Once the analysis is complete, the resulting CSV files are created, and these files are available to the user.</p>

<img src="https://github.com/ivanvykopal/Error-detection-system/blob/master/Images/ResultsConsole.png" alt="Result screen" width="850"/>

_Result screen_