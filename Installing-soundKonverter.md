There are two possible ways to install soundKonverter. The first one is to [compile it from its sources](#compile-source), the second one is to [install a precompiled package](#precompiled-packages) suitable for your distribution. Usually installing a precompiled package is easier than compiling it on your own.

### <a id="compile-source"></a>Compiling from sources

First you should make sure that all dependencies are installed.
soundKonverter will need the following packages to compile:
* kde development packages version 4.4 or higher
* taglib development package version 1.4 or higher
* cdparanoia development package
* libkcddb (sometimes kdemultimedia) development package
* gettext-tools
* cmake

All dependencies - and whether they are fulfilled - should be shown when running cmake.

Then open a console and change to the soundKonverter source directory and execute the following commands:

    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=`kde4-config --prefix` ..
    make
    sudo make install

In order to compile soundKonverter with debug information the commands will look like this:

    mkdir build
    cd build
    cmake -DCMAKE_INSTALL_PREFIX=`kde4-config --prefix` -DCMAKE_BUILD_TYPE=debugfull ..
    make
    sudo make install

Note: \`kde4-config --prefix\` should return the installation path of KDE. On some systems you might need to use kde-config.
Or you can just define a path by yourself, "/usr" will be fine for most systems.

In case you are using a multi-core CPU, you should append the -j option followed by the number of threads to use to the make command. E.g.: `make -j4` to use 4 threads.

#### Un-Installating soundKonverter

For uninstalling soundKonverter, open a console and change to the soundKonverter build directory.
(If you followed the instructions above it's the directory named "build" in the soundKonverter source directory.)
Then execute one of the following commands:

    sudo make uninstall

or

    sudo xargs rm < install_manifest.txt

In order to remove the soundKonverter configuration and kde integration, run the following commands:

    rm `kde4-config --localprefix`share/config/soundkonverterrc
    rm -r `kde4-config --localprefix`share/apps/soundkonverter
    rm `kde4-config --localprefix`share/kde4/services/ServiceMenus/add_replaygain_with_soundkonverter.desktop
    rm `kde4-config --localprefix`share/kde4/services/ServiceMenus/convert_with_soundkonverter.desktop

this will - depending on the location of your local kde directory - result in something like:

    rm ~/.kde4/share/config/soundkonverterrc
    rm -r ~/.kde4/share/apps/soundkonverter
    rm ~/.kde4/share/kde4/services/ServiceMenus/add_replaygain_with_soundkonverter.desktop
    rm ~/.kde4/share/kde4/services/ServiceMenus/convert_with_soundkonverter.desktop


### <a id="precompiled-packages"></a>Precompiled Packages

You can find soundKonverter packages for various distributions with a nice download interface and some instructions at:
http://software.opensuse.org/download.html?project=home:HessiJames&package=soundkonverter

#### Fedora
Fedora 19+ users please use yum to install:

    yum install soundkonverter

#### openSUSE
openSUSE users should either add the following installation source to yast: `http://download.opensuse.org/repositories/home:/HessiJames/<suse version>`  
eg.: `http://download.opensuse.org/repositories/home:/HessiJames/openSUSE_12.2` for openSUSE 12.2.  
Or add the KDE:Extra repository (includes a lot [more KDE applications](https://build.opensuse.org/project/packages?project=KDE%3AExtra)).  
eg.: `http://download.opensuse.org/repositories/KDE:/Extra/openSUSE_12.2` for openSUSE 12.2.  
More information about openSUSE KDE repositories: http://en.opensuse.org/KDE_repositories

Quick installation guide:  
Open the application launcher, start a terminal and enter the following commands (each line is one command, execute them by hitting [enter]):  
_Note: Replace "openSUSE_13.1" with your openSUSE version_  

    zypper addrepo --refresh http://download.opensuse.org/repositories/home:/HessiJames/openSUSE_13.1 soundKonverter
    zypper install soundkonverter

#### Ubuntu / Kubuntu / Debian
Ubuntu/Debian Packages are also available at `http://download.opensuse.org/repositories/home:/HessiJames`.
The packages in the xUbuntu repositories are suitable for Ubuntu as well as for all its derivatives (like Kubuntu).

Quick installation guide:  
Open the application launcher, start a terminal and enter the following commands (each line is one command, execute them by hitting [enter]):  
_Note: Replace "xUbuntu_12.04" with your Ubuntu version_  
_Note2: xUbuntu_12.10 packages aren't available right now, use the xUbuntu_12.04 packages instead_

    sudo -i
    wget http://download.opensuse.org/repositories/home:HessiJames/xUbuntu_12.04/Release.key
    apt-key add - < Release.key
    rm Release.key
    echo 'deb http://download.opensuse.org/repositories/home:HessiJames/xUbuntu_12.04/ /' >> /etc/apt/sources.list
    apt-get update
    apt-get install soundkonverter

#### OpenMandriva / ROSA Desktop Fresh

soundKonverter rpms can be found in the contrib repository. You can install it by executing: `urpmi soundkonverter`

#### Others

There are also CentOS Packages available at the [openSUSE Build Service](https://build.opensuse.org/) but they are not tested, so please tell me if something is wrong with them.  
If your distribution is not listed here, you should start an internet search, there might be precompiled packages for your distribution provided by somebody else.
But make sure the source is trustworthy of course...!

### Notes for packagers

soundKonverter creates two files dynamically on run time. They should be removed by a script when uninstalling soundKonverter. Just add the script below to the postun/postrm section of your package.

	# Remove files really unneeded and annoying after uninstalling soundkonverter

	# run only if last instance gets removed
	# rpm: 0
	# deb: remove
	if [ "$1" = "0" ] || [ "$1" = "remove" ]; then

		# get min UID limit
		MIN_UID=$(grep "^UID_MIN" "/etc/login.defs")
		# get max UID limit
		MAX_UID=$(grep "^UID_MAX" "/etc/login.defs")

		# use awk to print if UID >= $MIN_UID and UID <= $MAX_UID and shell is not /sbin/nologin
		USERS=`awk -F':' -v "min=${MIN_UID##UID_MIN}" -v "max=${MAX_UID##UID_MAX}" '{ if ( $3 >= min && $3 <= max && $7 != "/sbin/nologin" ) print $1 }' "/etc/passwd"`
		USERS="root $USERS"

		for USER in $USERS; do
			echo "cleaning up local files for user $USER"
			FILE=`sudo su -l $USER -c "kde4-config --path \"services\" --locate \"ServiceMenus/convert_with_soundkonverter.desktop\""`
			if [ -n "$FILE" ]; then
				echo "rm $FILE"
				rm "$FILE"
			fi
			FILE=`sudo su -l $USER -c "kde4-config --path \"services\" --locate \"ServiceMenus/add_replaygain_with_soundkonverter.desktop\""`
			if [ -n "$FILE" ]; then
				echo "rm $FILE"
				rm "$FILE"
			fi
		done

	fi

	exit 0
