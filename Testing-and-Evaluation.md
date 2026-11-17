# Testing and Evaluation

## Testing Overview

During our project, we used both automated and manual testing to check if our plugin was working the way we wanted it to.

We used automated testing to check different parts of our code and manual testing to see how everything worked together in BlueJ.

## Testing Tools

| Tool | Purpose |
|---|---|
| JUnit 5 | Writing and running our automated tests. |
| Maven | Running the tests and building the project. |
| JaCoCo | Checking our code coverage. |
| IntelliJ IDEA | Writing, testing and debugging our code. |
| BlueJ | Testing the plugin during coding sessions. |

## Automated Testing

We created 11 test classes with a total of 87 tests. We separated the tests based on the different parts of our plugin. This made it easier for us to figure out which part of the code was causing a problem whenever a test failed.

### Test Classes

| Test Class | Purpose | Number of Tests |
|---|---|---:|
| BlueJAnalyticsExtensionTest | Tests the main extension. | 18 |
| BlueJEventListenerTest | Tests how events from BlueJ are handled. | 5 |
| EditorActivityTrackerTest | Tests editor activity tracking. | 9 |
| EventModelsTest | Tests the different event models. | 10 |
| JsonExporterTest | Tests the export of data to JSON. | 5 |
| MethodDefinitionTrackerTest | Tests the tracking of method definitions and changes. | 12 |
| PdfReportGeneratorTest | Tests the generation of the PDF report. | 10 |
| ReportDataAggregatorTest | Tests how data is processed for the report. | 3 |
| SourceActivityTrackingTest | Tests the tracking of source code activity. | 10 |
| TelemetryAnalyzerTest | Tests the analysis of the collected data. | 2 |
| TelemetryCollectorTest | Tests the collection and storage of events. | 3 |
| **Total** | | **87** |

*Figure 1 and 2 – JUnit test classes*
<img width="800" height="236" alt="Screenshot 2026-11-17 145711" src="https://github.com/user-attachments/assets/7165895e-b4e2-42f0-b0b9-ae7a1130c8cc" />

<img width="802" height="555" alt="Screenshot 2026-11-17 145719" src="https://github.com/user-attachments/assets/2082d9d2-ebdb-4f99-9b75-c1100c62980e" />

## Automated Test Results

| Test Result | Value |
|---|---:|
| Total test classes | 11 |
| Total tests | 87 |
| Tests passed | 87 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Pass rate | 100% |
| Build status | SUCCESS |

All 87 of our tests passed without any failures or errors. Throughout the project, we ran our tests again whenever we made changes to the code to check that we did not break anything that was already working.

*Figure 3 – Final JUnit test results*
<img width="828" height="367" alt="Screenshot 2026-11-17 145734" src="https://github.com/user-attachments/assets/f1d2922e-5072-4123-9f2e-cfcc837c1b87" />


*Figure 4 – Successful Maven build*
<img width="803" height="347" alt="Screenshot 2026-11-17 145700" src="https://github.com/user-attachments/assets/809ae285-ca3f-4ca2-aab2-6298b808c837" />

## Code Coverage

We used JaCoCo to see how much of our code was being covered by the tests we wrote. A total of 23 classes were analysed.

| Package | Instruction Coverage | Branch Coverage |
|---|---:|---:|
| analytics | 64% | 63% |
| analytics.report | 82% | 68% |
| analytics.analysis | 65% | 57% |
| analytics.model | 90% | 100% |
| analytics.observer | 93% | 100% |
| analytics.tracking | 98% | 91% |
| analytics.factory | 90% | N/A |
| analytics.exporter | 100% | 100% |

Our exporter package had the highest instruction coverage at 100%, followed by our tracking package at 98%.

Although we met all the required coverage checks, some packages had lower coverage than others. If we had more time, we would focus on writing more tests for these packages.

*Figure 5 – JaCoCo code coverage results*
<img width="698" height="153" alt="Screenshot 2026-11-17 145833" src="https://github.com/user-attachments/assets/0a224a64-78f4-4ef4-a65c-d8d956d3c5dc" />

## Manual Testing

Even though our tests were passing in IntelliJ, we still had to check if the plugin was working properly in BlueJ.

We spent time editing code, compiling, introducing errors, fixing errors and running methods. We also looked through the JSON and PDF files to check if the information being collected matched what we were doing in BlueJ.

### Testing the Project Scope

| Feature | How We Tested It | Expected Result |
|---|---|---|
| Compilation tracking | Compiled code with and without errors. | Both successful and failed compilations are recorded. |
| Error tracking | Purposely introduced syntax errors. | Error messages and available line numbers are recorded. |
| Changes in error counts | Introduced errors and then fixed them. | Changes in the number of errors are recorded. |
| Time between compilations | Waited before compiling again. | The time between compilations can be determined. |
| Compilation duration | Compiled different Java classes. | The duration of each compilation is recorded. |
| Editor activity | Made several changes to the code. | Editing activity is detected and recorded. |
| Active time | Spent time working in the editor. | Estimated active time is recorded. |
| Idle time | Left the editor without making changes. | Idle time is recorded. |
| Class tracking | Created Java classes. | Class activity is recorded. |
| Method tracking | Added and changed methods. | Detected method changes are recorded. |
| Method execution | Created objects and ran methods. | Method executions are recorded. |
| JSON export | Checked the generated JSON file. | The collected information is saved. |
| PDF generation | Reviewed the generated PDF report. | Statistics, graphs and other information are displayed. |
| Recommendations | Tested different levels of editing activity. | Feedback is given based on the student's activity. |

We paid particular attention to compilation errors, changes in error counts and the time between compilations since these were the main focus of our project.

## Demonstration Scenarios

For our demonstration, we decided to use three different coding scenarios instead of just one. We wanted to see how the reports and recommendations would change depending on how active the student was.

### Scenario 1 – High Editing Activity

For our first scenario, we used a HelloWorld class with two methods. We made several changes to the code, compiled multiple times, introduced a compilation error and then fixed it. We also created an object and executed a method.

We wanted this scenario to represent a student who was actively editing their code, compiling regularly and working through errors.

*Figure 6 – High activity PDF report*
[analytics-report.pdf](https://github.com/user-attachments/files/34990978/analytics-report.pdf) 

### Scenario 2 – Medium Editing Activity

For our second scenario, we used a Calculator class. We changed the method from addition to subtraction and also introduced and fixed a compilation error.

We made fewer changes compared to the first scenario to see how this would affect the statistics and recommendations in the report.

*Figure 7 – Medium activity PDF report*
[analytics-report.pdf](https://github.com/user-attachments/files/34991073/analytics-report.pdf)

### Scenario 3 – Low Editing Activity

For our last scenario, we used a simple class called LowActivity. We only made a few changes to the code and left a period of inactivity before compiling again.

We wanted to see how the plugin handled a session with less editing activity and how this would affect the feedback given to the student.

*Figure 8 – Low activity PDF report*
[analytics-report.pdf](https://github.com/user-attachments/files/34991149/analytics-report.pdf)

### Comparing the Three Scenarios

We compared the reports from the three coding sessions by looking at the editing events, compilation attempts, active time, idle time and recommendations.

One thing to keep in mind is that having fewer editing events does not always mean that a student is struggling with programming. They may have understood the task and completed it without needing to make many changes.

The recommendations are just meant to give students some feedback based on their activity during that session.

## Problems Encountered During Testing

Testing and debugging took up more time than we originally expected. There were times when our code built successfully in IntelliJ but did not work the way we wanted it to in BlueJ.

We also had some problems with idle time tracking and the information being displayed in the PDF report.

We had to go back through our code, make changes, rebuild the plugin and test it again several times.

All three of us helped with debugging and tried to figure out what was causing these problems. There was a lot of trial and error, but it helped us understand our code better and how the different parts worked together.

## Overall Evaluation

Overall, we were happy with the results of our testing. We were able to get all 87 of our automated tests to pass and meet the required code coverage checks.

Testing directly in BlueJ was also useful because we found problems that we might not have noticed by only running our JUnit tests.

There are still some things we would like to improve, especially the accuracy of editor tracking and idle time. However, we were able to get the plugin to collect information and generate the reports we originally wanted.

## Demonstration Video

Our demonstration video shows how our plugin works in BlueJ, our testing process and the reports generated from the three different coding scenarios.

[Watch our BlueJ Analytics Demonstration Video](INSERT_VIDEO_LINK)