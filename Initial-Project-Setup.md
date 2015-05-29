## Project Setup
To setup the Droid Check we need to go through the following steps

### Pre-requisites
1. We will need the Android SDK, and java installed and configured on the machine. 
2. We will also need Maven configured on the machine. (Download at: [Maven Download](https://maven.apache.org/download.cgi) and find maven basic tutorials at: [Tutorial 1](http://www.mkyong.com/tutorials/maven-tutorials/), [Tutorial 2](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html))
3. We will also need the sample APK files, both benign and malicious. Refer to Downloading APK wiki for the links.

### Project File setup
The project contains a "project.properties" file, where configurations parameters need to be added. Following entries are required in the file:   
    `android.samples.path <should be the path where sample apks are stored>`   
Note: The above path should refer to a directory, which further has the following directory stucture   
    `   --ANDROID.SAMPLES.PATH    
          --benign   
            --apks \<benign sample APKs must be stored here\>   
         --malicious   
            --apks \<malicious sample APKs should be stored here\>   `
    `  android.sdk.path \<Path to android sdk\>   
       android.build-tools.version \<version of build tools to use for static analysis\>   
       android.avd.systemimage.version \<version of AVD system image to use for analysis\>   
       droidcheck.results.path \<Path where the result of analysis should be stored\>  `