### Update JDK Version for Gradle Build (e.g., from 17.x.x to 21.x.x)

1. Locate the **update-jdk.sh** script
Check if the **update-jdk.sh **file is available in the project’s root folder.

2. Run the update-jdk.sh script
Execute the script by running the following command: **source update-jdk.sh**

3. Provide JDK Path
When prompted, enter the path to the local JDK folder (e.g., /path/to/java/jdk-17.x.x or /path/to/java/jdk-21.x.x).

4. Impact on Current Terminal Session: The script will set the specified JDK version only for the current terminal session.

Note: The default system-wide JDK will not be changed.