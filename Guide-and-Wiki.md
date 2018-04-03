Hanabi (v2) wiki
================

**This is just a simple guide on how to get started with `Hanabi (v2).`**
* Just edit "conf.yml" and add your applications
* Make sure you use full location for AppImage _(/home/$USERNAME/path/to/where/AppImage/is/found)_
* Please make sure that there are no duplicates.
  1. Use `A-Z` for AppImages.
  2. Use numbers for normal applications.

Set Hanabi main workspace to where you start Hanabi on since it will return back to it after launching the application. Default is workspace 1. To avoid issues, just let it start the application first before moving workspaces. 

**Don't forget to (in "conf.yml"):**
1. Specify the proper command, name, type, and workspace on where you want it to be spawned on.
2. The command is case sensitive, set it to how you start you application from the terminal.
3. There are only two types of applications that you need to specify in the configuration file, they are **"cli" and "gui"**, it is important to know if you application is which type.