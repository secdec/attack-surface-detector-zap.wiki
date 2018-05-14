## Attack Surface Detector Plugin Installation
***
### Install OWASP ZAP
1.	Download and install the latest build of OWASP ZAP from https://github.com/zaproxy/zaproxy/wiki/Downloads
2.	Launch application.
***
### Building Attack Surface Detector
1.  Install Maven. - https://maven.apache.org/install.html
2. Clone Attack Surface Detector repository - https://github.com/secdec/attack-surface-detector-zap 
3. Navigate to the Source Code Directory, open terminal and run the command `mvn clean package`
4. The plugin will be located in the target folder named attacksurfacedetector-release-#.zap
***
### Install Attack Surface Detector Plugin
1. Go to File > Load Add-On File.
2. In the popup, browse to attacksurfacedetector-release-#.zap
3. Click Open (Note: The plugin file must be named attacksuracedetector-release-#.zap, where "#" is some number. This should be the default name when you download/grab the plugin.)
4. Notice that selecting the green plus sign on the status bar now has an option for the Attack Surface Detector panel.


