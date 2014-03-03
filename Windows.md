## Meteor for Windows

Meteor is an open-source platform for building top-quality web apps in a fraction of the time, whether you're an expert developer or just getting started.

This is an unofficial port for Windows.

To install just run: [LaunchMeteor.exe](https://win-install.meteor.com/LaunchMeteor.exe) (supporting release 0.7.1.2)

This will install Meteor to a .meteor directory in your %LOCALAPPDATA% folder (or %APPDATA% on WinXP).
You may need to add exclusions to your firewall for the node.exe program in there.

If you previously installed Meteor via the MSIs, I suggest that you uninstall them first (or be careful about which meteor.bat file you end up selecting).

Currently [Meteorite](http://oortcloud.github.io/meteorite/) (meteor package manager) does not support Windows, however there is work in progress to get it working [here](https://github.com/oortcloud/meteorite/pull/224). There are also plans to incorporate a package manager into the core: (from https://github.com/meteor/meteor/wiki/Contributing-to-Meteor)

> We will be folding direct support for Atmosphere packages into Meteor before 1.0. After that, you won't need the separate mrt tool to use or publish them, and updating your application's Meteor release will automatically update each package to its correct version.

The previous MSI based Meteor package is still available [Here](https://copy.com/b8J7z1DPnxsG/Meteor_0.6.4.1-win1.msi?download=1) Version 0.6.4.1-win1


Note that there is an alternative method to run Meteor on Windows using a Vagrant Linux virtual machine. If you feel this may be better for you, have a look [here](http://win.meteor.com/).

## Platform Support

* Win7 (x86 and x64): all builds OK, but please use at least 0.6.2
* Win2008, Win2008R2: Largely untested. 0.6.2.1-rev2 works on Win2008R2.
* WinXP (x86 and x64): use at least 0.6.2.1-rev2, 0.6.3
* Win8/WinServer2012: 0.6.3.1 known to work
* Vista/Win2000: Untested

Since 0.6.3.1-multimongo the version of MongoDB used depends on your platform:
* v2.0.8-386 (32-bit) for Windows XP, 2000, and 2003
* v2.4.3-x86_64-2008plus for 64-bit platforms since 2008 R2 (inc. Win7)
* v2.4.3-x86 (32-bit) for 32-bit platforms and Vista or 2008 R1

## Contributors

Hi, I'm [Stephen Darnell](https://github.com/sdarnell) and your maintainer, please sit back and enjoy the ride.

This port was derived from the 0.5.9 port of Meteor by [Tom Wijsman](https://github.com/TomWij/meteor) and [Mathieu Bouchard](https://github.com/matb33).

## Known Issues

* ~~The installer has problems with NTLM web proxies due to a bug in .Net 2.0. Work-around is to download the package separately, or use an app config file. See [Issue20](https://github.com/sdarnell/meteor/issues/20)~~
* `meteor upgrade` needs the version to be specified to get the upgrader to run. If not, just run `meteor add  standard-app-packages`
* For outstanding issues see [here](https://github.com/sdarnell/meteor/issues).
* ~~Applications get created and deployed with a version of 'none'. Whilst this works, it is not ideal.~~ Use warehouse version instead.
* ~~The warehouse form of deployment isn't currently supported - just fixed version MSIs for now.~~
* ~~The sheer number of files mean the MSI install is much slower (and bigger) than expected.~~
* ~~Still using an older version of Mongodb to enable support for Windows XP (Mongodb no longer supports XP)~~

## Recent Changes

* 02-Mar-2014: Updated to 0.7.1.2 (node 0.10.25)
* 31-Dec-2013: Updated to 0.7.0.1 (node 0.10.22)
* 05-Nov-2013: Updated to 0.6.6.3
* 23-Oct-2013: Updated to 0.6.6.2 (node 0.10.21)
* 13-Oct-2013: Updated to 0.6.6.1
* 10-Oct-2013: Updated to 0.6.6
* 06-Sep-2013: Updated to 0.6.5.1.
* 25-Aug-2013: Fixed some long file name issues (improved the situation a bit)
* 23-Aug-2013: Updated to 0.6.5 (just warehouse, no MSI).
* 25-Jul-2013: Updated warehouse install package to 0.6.4.1 and fixed typo that prevented updates from working.
* 23-Jul-2013: Update to core meteor 0.6.4.1 (security fix to bson)
* 11-Jun 2013: Update to core meteor 0.6.4 (auth changes, and some package updates: connect, http-proxy, underscore).
* 09-Jun 2013: Improvements to re-starting on file changes, and enable Win7 compatibility mode on Win8.
* 23-May 2013: Fixed path issue with bundling packages [Issue#5](https://github.com/sdarnell/meteor/issues/5)
* 18-May 2013: Pick the best mongodb at runtime (XP gets a legacy version, and newer x64 platforms get the latest x64 version) 
* 16-May 2013: Updated to Meteor 0.6.3 and then 0.6.3.1
* 09-May 2013: Avoid use of symlinks (now works on WinXP). Improve meteor.bat, and recursive delete code. 
* 25-Apr 2013: Take 0.6.2.1 changes (fix github auth)
* 22-Apr 2013: Fixed deploy and bundle commands. Updated 0.6.2 installer with change.
* 19-Apr 2013: Fixed issue with serving static content. Updated 0.6.2 installer with change.

## Previous Releases

* 23-Jul-2013: [Version 0.6.4.1-win1](https://copy.com/b8J7z1DPnxsG/Meteor_0.6.4.1-win1.msi?download=1) Update to core meteor 0.6.4.1 (security fix to bson).
* 11-Jun 2013: [Version 0.6.4-rev1](https://copy.com/4Oh7ybf07e6I/Meteor_0.6.4-rev1.msi?download=1) Update to core meteor 0.6.4 (auth changes, and some package updates: connect, http-proxy, underscore).
* 09-Jun 2013: [Version 0.6.3.1-rev4](https://copy.com/WmreTgERHJEd/Meteor_0.6.3.1-rev4.msi?download=1) Improvements to re-starting on file changes, and enable Win7 compatibility mode on Win8.
* 23-May 2013: [Version 0.6.3.1-rev3](https://copy.com/sHnP3F6neUTI/Meteor_0.6.3.1-rev3.msi?download=1) 0.6.3.1 multimongo with fix for bundling packages [Issue#5](https://github.com/sdarnell/meteor/issues/5)
* 18-May 2013: [Version 0.6.3.1-multimongo](https://docs.google.com/uc?export=download&id=0B4Vwungdd_-RYnRaNE04SUZuZ00) - Picks best mongod for your platform at runtime (e.g. Win7 x64 now uses MongoDB 2.4.3-x86_64-2008plus)
* 16-May 2013: [Version 0.6.3.1](https://docs.google.com/uc?export=download&id=0B4Vwungdd_-RWVR3RXBVVGw0dTA) - Updated to Meteor 0.6.3.1
* 09-May 2013: [Version 0.6.2.1-rev2](https://docs.google.com/uc?export=download&id=0B4Vwungdd_-ReFIxSHo2enliZnM) - Fix for WinXP avoid use of symlinks
* 25-Apr 2013: [Version 0.6.2.1](https://docs.google.com/file/d/0B4Vwungdd_-RbGlzVmN6RzYyQ3M/edit?usp=sharing) - Included github auth fix from meteor 0.6.2.1 
* 22-Apr 2013: [Version 0.6.2](https://docs.google.com/file/d/0B4Vwungdd_-RQ281TzNmSmRlOVE/edit?usp=sharing) - Fixed deploy and bundle commands.
* 20-Apr 2013: Version 0.6.2 - Fixed static content serving
* 18-Apr 2013: Version 0.6.2 - Initial version. Use updated version.
* 15-Apr 2013: [Version 0.6.1](https://docs.google.com/file/d/0B4Vwungdd_-RWlFMWGh4UjVwUzQ/edit?usp=sharing)
* 06-Apr 2013: [Replacement fibers.node for 0.5.9/0.5.7](https://docs.google.com/file/d/0B4Vwungdd_-RMGhKdjlXcUNTYk0/edit?usp=sharing)
* 17-Mar 2013: [Version 0.5.9](https://docs.google.com/file/d/0B4Vwungdd_-RNndQQXFWS3Ayb1U/edit?usp=sharing)
* 26-Feb 2013: [Version 0.5.7](https://docs.google.com/file/d/0B4Vwungdd_-RbnlmMkk4YllYaFE/edit?usp=sharing)