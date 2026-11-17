# BlueJ Analytics Project Wiki Home Page

### Project Name: BlueJ Analytics

### Team Members
* 816042335 – Anthony Lakicharan
* 816043852 – Kaitlyn Sookram
* 816043314 – Kaydance Hamilton

**BlueJ Analytics** is a Java extension we developed to track and analyse students' programming activity while using BlueJ. It records things like code edits, compilation attempts, errors, and method executions. The information collected is then saved in a JSON file and used to generate a PDF report that summarises the student's activity.

### Problem Being Addressed

BlueJ allows students to write, compile, and run Java programs, but it does not provide a detailed breakdown of what happens during a coding session. For example, students cannot easily see how much time they spent editing code, how many compilation errors they made, or how their work progressed throughout the session.


We developed BlueJ Analytics to help with this by recording these activities automatically, so students can look back at their coding sessions and see what happened.

### Main Purpose and Objectives

The main purpose of BlueJ Analytics is to give students and lecturers a better idea of what happens during the programming process. Instead of only seeing the finished program, they can also review the activities that took place while it was being developed.

Our main objectives are to:

- Track code edits and periods of inactivity.
- Record successful and failed compilation attempts.
- Keep track of compilation errors and their line numbers.
- Monitor class changes and method executions.
- Save the collected information in a JSON file.
- Generate a PDF report showing the student's programming activity.
- Apply object-oriented programming concepts and design patterns throughout the project.

### Current Scope

BlueJ Analytics is a Java extension designed to track students' programming activity, mainly focusing on compilation errors and how they change over time. The plugin records the number of errors found during each compilation and compares it with the previous compilation to show whether the number of errors has increased or decreased. It also tracks the time between compilations to help students understand their progress and how much time they spend working through errors. The main focus is on syntax errors, as the plugin is intended to help students improve their efficiency rather than automatically correct their code.

The project produces two main outputs: a JSON file and a PDF report. The JSON file stores the collected information in a more detailed format, including compilation timestamps, error counts, compilation duration, and changes in error counts. The PDF report presents this information in a simpler way using summaries, statistics, and graphs where useful. For example, a bar graph can help students see how their error counts change between compilations.

The plugin is also designed to collect data during a BlueJ session without significantly affecting the application's performance. Session data is kept in memory while the extension runs, with the option of exporting it for later review. The project also considers performance when handling data collection and report generation.

The PDF report also provides recommendations based on the student's editing activity, compilation success rate and idle time. These recommendations are meant to help students identify areas where they can improve. The plugin does not automatically fix errors, grade assignments or determine a student's programming ability.

### API Documentation (Javadoc)

Javadoc was used to document the classes, methods and fields in our project. This makes it easier for other developers to understand the code and how the different parts of the system work.

Main API :[JavaDocs.zip](https://github.com/user-attachments/files/34941515/JavaDocs.zip)


Test API :[TestJavaDocs.zip](https://github.com/user-attachments/files/34941522/TestJavaDocs.zip)





