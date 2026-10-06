BUFFINDEX v1.0.0
A decision support system for multi-trait buffalo selection
=====================================================

1. ABOUT BUFFINDEX
------------------

BuffIndex is a decision support tool developed to calculate selection index values for Murrah buffaloes. The current version is designed for guest users and supports two traits: 305-Day or Standard Lactation Milk Yield (SLMY) and Age at First Calving (AFC). The index value is computed using the Bayesian Assisted Selection Index logic.

2. KEY FEATURES
---------------

- Animal data upload and bulk processing.
- Calculation results and animal ranking.
- Export or download of results.
- Local configuration and activity logs.

3. SYSTEM REQUIREMENTS
----------------------

- Microsoft Windows operating system.
- Permission to run the application and write files to its application folder.
- Sufficient disk space for input data, output files, and application logs.

BuffIndex is distributed as a packaged Windows executable. A separate Python installation should not normally be required.

4. INSTALLATION AND LAUNCH
--------------------------

1. Extract the complete BuffIndex release package to a folder on your computer.
2. Keep the executable and all accompanying files and folders together.
3. Open the extracted folder.
4. Double-click BuffIndex.exe to launch the application.
5. Wait for the application interface to load.
6. If the application opens in your web browser, keep BuffIndex running while using the interface.
7. Close the application using its normal exit procedure when finished.
8. For a complete step-by-step guide to installation, launching, and using the application, please refer to the accompanying user manual.

For best results, run BuffIndex from a local folder where your Windows account has permission to create and modify files.

5. FIRST-RUN CONFIGURATION AND FILES
-----------------------------------

BuffIndex may create the following files in its application directory when they do not already exist:

config.json
Stores application configuration, user account information, and trait settings.

uploads_log.json
Stores upload activity information.

calculations_log.json
Stores calculation activity information.

Do not rename, move, or delete these files while the application is running.

The application folder must be writable so that BuffIndex can create and update its configuration and log files.

Back up these files before making manual changes. Incorrectly editing a configuration file may affect application operation.

6. SUPPORT
------------

For technical assistance, use the official contact details provided in the accompanying release documentation.

When reporting an issue, include:

- Application version: BuffIndex v1.0.0
- Windows version
- Description of the problem
- Steps followed before the error occurred
- Complete error message, if available

Do not include passwords or confidential research data in support requests.

7. VERSION INFORMATION
-----------------------

Application Name: BuffIndex
Version:          1.0.0
Application Type: Windows desktop application

=====================================================
END OF README
=====================================================
