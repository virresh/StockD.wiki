# How to download StockD?  
You will get the downloadable files at https://github.com/virresh/StockD/releases/latest .
#### How to know which files to download?
Download the .zip file corresponding to your operating system. For example, if you are using Windows, download [StockD_Windows_x64.zip](https://github.com/virresh/StockD/releases/download/4.0/StockD_Windows_x64.zip), If you're using Linux, download [StockD_Linux_x64.zip](https://github.com/virresh/StockD/releases/download/4.0/StockD_Linux_x64.zip) etc. 
Note that links to zip files on this page can be outdated, hence it's recommended to download from the above link to always get the latest release.

# How to use StockD?  

## For v4.1 and newer
- Install Microsoft dot net (latest version. >= version 4.8 is recommended) from https://dotnet.microsoft.com/download/dotnet-framework
- Download the latest release from https://github.com/virresh/StockD/releases/latest.
- Run the .exe on Windows

*Note* - You do not need to install anything for the 64-bit Linux version

## For v4.0
- Unzip the downloaded file (You may need an application like 7-zip if your platform doesn't have native .zip support)
- Please extract the files into a new directory. Do not just double click. Use right-click, and then select Extract To / Extract Here, or whatever similar option you have.
- On Windows:  
Simply double click on Launcher.bat, that's all.
- On Linux and MacOS:  
Open a terminal and navigate to the unzipped location. Now from the terminal, type `./Launcher.sh` or `./LauncherMac.sh` as applicable

# Understanding the GUI
The main has a from date and a to date. This marks the interval within which you want to download data for. Select this interval and click download, your download should start.  
For a detailed set of configuration, you can open the preferences window. You'll find various options for customizing the downloader, for e.g the location of downloaded files, the server to download from, skipping over weekends etc etc.

### What are Link Profiles?  
NSE has three different links on which it serves data. Some links stop working at times and this becomes a problem. To prevent this, I've introduced a dynamically load-able link profile. This profile has links to all the servers. Load whichever profile you wish to use, and the data will be downloaded from there.
The three available profiles are:  
- NSE Old: This is NSE's www1 server
- NSE Daily: This is NSE's "daily" server. The one that you will see on the new official website under "daily" section
- NSE Archives: This is NSE's "Archives" server. The one that you will see on the new official website under "archives" section

Note: These profiles are hosted online using Github-Pages. You can see the exact files at: https://github.com/virresh/StockD/tree/gh-pages
You can create your own profiles and load them locally as well using file://\<path to your json\>. However, be wary that these strings are processed by Java 11's String.format function, so you might need some programming knowledge to create the correct string. 
Also, only "HTTP get" servers will work.

# Do I need Java/Python?
### For v4.1 and newer
You need to have Microsoft Dot Net framework >= 4.8 installed (https://dotnet.microsoft.com/download/dotnet-framework).
Nothing is required for Linux version.
Also no need to install Java / Python. These are shipped with the software itself.

### For v4.0
No, you don't to download anything other than the zip files from the download page. Starting from Java 9, Oracle will not provide any more JRE binaries. Hence you cannot get "java" even if you wanted to. You will need to install the developer version (JDK), and then you can use the cross-platform "StockD.jar" from the releases.

However, I have already provided platform-specific JREs necessary for running the application in the platform-specific corresponding zip files. I advise you to make use of them.

# How to report Bugs?
Use Github Issues: https://github.com/virresh/StockD/issues

# How to get help?
I've created a chatroom for all StockD users to connect with each other. You're welcome to use it: https://gitter.im/virresh/StockD

# How to contribute?
You can find information on contributing at https://github.com/virresh/StockD/wiki/Contributing

# Known Limitations  
- The indices selected in the preferences do not affect Equity Data. They are only for the indices data that is downloaded separately. Also many of them do not work. I've ported them as-is from the old software, however, it doesn't seem to be working. If someone can help figure this out, it'll be great.
- Options and Currency Futures does not work. I was not able to understand the data fully and was short on time, so they are just there and do not work at the moment.

# Tips  
- Uncheck all indices if you only need data of scrips. This will improve the speed
- If downloading large historical data, download in off-market hours, especially night time. 
- When closing the preferences window, saving preferences takes a while. So if it seems like the PC hanged, it has not, it's working in the background. Please be patient.