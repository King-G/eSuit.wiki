# Implementation in your own project:
1. Download the project from github.
2. Build a "release" version of the eSuitLibrary using Visual Studio.
3. Go to the eSuit folder under: '\eSuit\eSuitLibrary\bin\Release'
4. Copy eSuitLibrary.dll to the project you want to use.

# Modding
When it comes to modding every game is different.
two options can be taken here: Use of the external library or IPC using eSuit Manager

## 1. Use of external library
Download the latest eSuitLibrary and reference it from your mod.

## 2. eSuit Manager
If you can't use the eSuitLibrary in your mod. You can use HTTPRequests from your mod to communicate with the eSuitManager that handles the eSuit Hardware.  

1. Download the project form github.  
2. Build a "release" version of the eSuitManager.  
3. Go to the eSuitManager folder under: '\eSuit\eSuit_Manager\bin\Release'
4. Copy 'eSuit_Manager.exe', 'eSuit_Service.dll' & 'eSuitLibrary.dll' to your preferred destination folder.  
5. Open 'eSuit_Manager.exe'(**as administrator**) & connect the eSuit.
6. Open your webbrowser.
7. Commands  
7.1 Check connection -> http://localhost:6969/connected (true = connected, false = disconnected)  
7.2 Check eSuit Port -> http://localhost:6969/currentport (Empty string when there is none)  
7.3 Get the log -> http://localhost:6969/GetLog  
7.4 Execute a hit -> http://localhost:6969/executehit?hitplace=FULLBODY&volts=20&duration=100 (true = hit executed, false = hit was not executed)  


