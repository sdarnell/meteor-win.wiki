## Meteor for Windows

Meteor is an open-source platform for building top-quality web apps in a fraction of the time, whether you're an expert developer or just getting started.

This page is an unofficial port for Windows, and both of the versions below are pretty stable and reliable, but have not been updated to the match the latest core versions of Meteor.  The reason for this is that the Meteor Development Group have been working on an official Windows version, and it makes more sense for me to assist them rather than forever playing catchup.

For more information about the **official** Windows preview, see: https://github.com/meteor/meteor/wiki/Preview-of-Meteor-on-Windows

### Official Windows Port

The official Windows preview is in an excellent state and is your best bet to and the following details and links are only here for historical reference.

This is the link you want: https://github.com/meteor/meteor/wiki/Preview-of-Meteor-on-Windows

### Meteor 0.8.3 STABLE (OLD)

Of the unofficial port, this version is probably the most responsive. To install just run: [LaunchMeteor.exe](https://win-install.meteor.com/LaunchMeteor.exe) (supporting release 0.8.3 STABLE)

This will install Meteor to a .meteor directory in your %LOCALAPPDATA% folder (or %APPDATA% on WinXP).
You may need to add exclusions to your firewall for the node.exe program in there.

### Meteor 0.9.x NEWER but LESS STABLE (new package system)

This version has been updated with the newer package system which may be required if you need to include newer packages or publish your own packages.

To install the release candidate of 0.9.0.1 for Windows follow these steps:
* Move your existing meteor install out of the way.
    * `cd %LOCALAPPDATA%`
    * `ren .meteor .meteor_0.8.3`
* Download and run: [LaunchMeteor09.exe](https://win-install.meteor.com/LaunchMeteor09.exe)

Technically, this release is known by the snappy version: `windows:METEOR@0.9.0.1-rc4`

As far as I can tell most things seem to work including deploying to meteor.com and loading packages such as iron:router. Hopefully you'll have fun, but please raise issues if you find something that doesn't work.

If you need to switch back to 0.8.3, just rename the `.meteor_0.8.3` directory back to `.meteor`.

## Alternatives to native Windows

Note that there is an alternative method to run Meteor on Windows using a Vagrant Linux virtual machine. If you feel this may be better for you, have a look [here](http://win.meteor.com/).

## Platform Support

* Win7 (x86 and x64): all builds OK, but please use at least 0.6.2
* Win2008, Win2008R2: Largely untested. 0.6.2.1-rev2 works on Win2008R2.
* WinXP (x86 and x64): use at least 0.6.2.1-rev2, 0.6.3
* Win8/WinServer2012: 0.6.3.1 known to work
* Vista/Win2000: Untested

Since 0.6.3.1-multimongo the version of MongoDB used depends on your platform, currently:
* v2.0.8-386 (32-bit) for Windows XP, 2000, and 2003
* v2.4.9-x86_64-2008plus for 64-bit platforms since 2008 R2 (inc. Win7)
* v2.4.9-x86 (32-bit) for 32-bit platforms and Vista or 2008 R1

## Contributors

Hi, I'm [Stephen Darnell](https://github.com/sdarnell) and your maintainer, please sit back and enjoy the ride.

This port was derived from the 0.5.9 port of Meteor by [Tom Wijsman](https://github.com/TomWij/meteor) and [Mathieu Bouchard](https://github.com/matb33).

## Known Issues

* For outstanding issues see [here](https://github.com/sdarnell/meteor/issues).

As of 0.8.1 OAuth encryption is not supported. This is due to the node-aes encryption package.

For some people, fibers asserts. We don't have a solid explanation for this yet, but a work-around that seems to work is to enable a compatibility layer:
```
set __COMPAT_LAYER=WIN7RTM
or
set __COMPAT_LAYER=Win2000
```

## Recent Changes

* 24-Oct-2014: 0.9.0.1-rc3
* 02-Aug-2014: Updated to 0.8.3 and added meteor.exe next to meteor.bat.
* 09-Jul-2014: Updated to 0.8.2
* 23-May-2014: Updated to 0.8.1.3
* 15-May-2014: Updated to 0.8.1.2
* 06-May-2014: Updated to 0.8.1 and 0.8.1.1
* 24-Apr-2014: Updated to 0.8.0.1
* 29-Mar-2014: Updated to 0.8.0 (Blaze)
* 22-Mar-2014: Updated to 0.7.2
* 16-Mar-2014: Published blaze-rc1
* 04-Mar-2014: Published blaze-rc0
* 02-Mar-2014: Updated to 0.7.1.2 (node 0.10.25)

## Previous Releases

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