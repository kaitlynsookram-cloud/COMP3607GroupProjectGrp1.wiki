# How to Run the Project
## Requirements

Before running the project, make sure you have the following installed:
Java JDK 17
BlueJ 6.0.1
IntelliJ IDEA
Maven

## Step 1: Download the Project
Go to our GitHub repository and download or clone the project.
https://github.com/kaitlynsookram-cloud/COMP3607GroupProjectGrp1 
Once downloaded, open the project in IntelliJ IDEA and allow Maven to load the dependencies.

## Step 2: Set Up the Project
Make sure Java 17 is selected as the Project SDK in IntelliJ.
Open the pom.xml file and check that the path to bluej.jar matches where BlueJ is installed on your computer. You may need to change this path depending on where you installed BlueJ.

## Step 3: Build the Project
Open the terminal in IntelliJ and run:
mvn clean verify
This runs the tests and builds the project. Once you see BUILD SUCCESS, open the target folder.
Inside this folder, you should see:
analytics-plugin-1.0-SNAPSHOT.jar

## Step 4: Add the Extension to BlueJ
Close BlueJ before doing this.
Copy the JAR file from the target folder and paste it into the BlueJ extensions2 folder.
If you already have an older version of the extension in the folder, replace it with the new one.
Open BlueJ again and the extension should load automatically.

## Step 5: Use the Extension
Create a new project in BlueJ and add a Java class.
You can write code, make changes, compile the class, fix errors and run methods as you normally would in BlueJ.
The extension runs in the background and records these activities. There is no need to manually start the extension every time you make a change.

## Step 6: View the Reports
On Windows, open File Explorer and following this path:
USERPROFILE>>bluej
You should see two files:
analytics-session.json
analytics-report.pdf
The JSON file contains the raw data collected during the session.
The PDF file shows a summary of the student's activity, including compilation results, errors, editing activity, active and idle time, graphs and recommendations.

## Step 7: Run the Tests
To run the JUnit tests, open the terminal in IntelliJ and enter:
mvn test
To run the tests and generate the coverage report, use:
mvn clean verify
Once this is finished, open:
target/site/jacoco/index.html
Open this file in your browser to view the test coverage report.

## Troubleshooting
If the extension is not working, make sure that the correct JAR file is in the extensions2 folder and that BlueJ was restarted after adding it.
If the project is not building, check the Java version and the path to bluej.jar in the pom.xml file.
