For those of you who use Meteor on Windows, I'd like to give a quick update
on warehouse support.  I now have an experimental version that more closely
mirrors the non-Windows install and update mechanisms.

The Linux/Mac install process is managed by a 'launch-meteor' shell script
that is downloaded using curl. It downloads and extracts a bootstrap tarball
to `$HOME/.meteor` (the local 'warehouse').

Windows doesn't have curl/sh/tar or even a built-in unzip that's easy to
get at. So instead I chose to use an .exe that performs the equivalent.
It downloads and extracts a tarball to `%LOCALAPPDATA%\.meteor` which is
the appropriate place on Windows (or `%APPDATA%\.meteor`) for WinXP.
The bootstrapper is a .Net 2.0 AnyCPU binary.

One alternative (I rejected) was to go for a PowerShell script in a similar
way to Chocolatey (http://chocolatey.org/). Whilst I really like PowerShell,
bootstrapping it far from trivial.

Just like the non-Windows script, you can override the location of the
local warehouse by setting `METEOR_WAREHOUSE_DIR`.

After installation the bootstrapper updates the user `PATH` variable, so new
console windows will be all set for meteor.

Unlike the MSI installer, as the bootstrapper just copies files to a user
area and updates the user PATH it doesn't need local admin rights.
(The current MSI is a system-wide package rather than per-user)

One key difference on Windows is that the warehouse does not use symbolic
links due to platform issues (bucket load of pain). However, Meteor doesn't
make much use of symlinks in the warehouse anyway.

There are some improvements needed to the website behind the windows
warehouse, but things seem to work well. It is still experimental though.
If you fancy giving it a whirl, run the executable at:
- https://win-install.meteor.com/LaunchMeteor.exe

It is probably best to remove existing Meteor versions, but you don't have
to so long as you are careful about invoking the right `meteor.bat`.

And if it all goes pear shaped, you can simply delete the
`%LOCALAPPDATA%\.meteor` directory, and edit your user `PATH` variable.

Please send me feedback directly (to avoid spamming the group), or if
something doesn't work raise an issue at: https://github.com/sdarnell/meteor

Finally, I don't plan on stopping support for the MSI installers just yet.

Regards,
 Stephen
 
By the way, here's a bit of trivia about the bootstrap package:
- The bootstrap executable is 12 KB
- The bootstrap tar.gz is 25.2 MB (75.9 MB uncompressed file data) 
- It contains 6616 files in 1598 directories
- (similar numbers to the MSI and non-Windows packages)
