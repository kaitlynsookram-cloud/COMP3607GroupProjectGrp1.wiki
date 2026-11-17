# Known Limitations and Future Improvements

Although we were able to get our plugin working, there are still some limitations and things that we would like to improve. During development and testing, we came across a few issues that made us realise where our plugin could be improved in the future.

## Known Limitations

### Editor Activity Tracking

Our plugin can detect changes made in the editor, but it does not track every individual keystroke. Because of this, the number of editing events may not always reflect the actual amount of work done by the student.

### Active and Idle Time

The active and idle times shown in the report are estimates. For example, a student might be reading their code or thinking about how to fix an error without making any changes. The plugin may see this as idle time even though the student is still working.

### Compilation Errors

Our plugin focuses on compilation errors. It does not detect logical errors where the code compiles successfully but gives the wrong output.

### Time Between Compilations

Although our plugin records the time between compilations, this does not always tell us exactly how long a student took to fix an error. They may have been doing something else before compiling again.

### Student Recommendations

The recommendations are based on the information collected during a coding session. However, every student works differently. A student who makes fewer changes to their code is not necessarily struggling with programming.

### Saving Previous Reports

The JSON and PDF files use the same file names, meaning that previous reports can be overwritten. If a student wants to keep an older report, they would need to save a separate copy.

### Compatibility

We mainly developed and tested our plugin using BlueJ 6.0.1. We have not tested it extensively with other versions of BlueJ.

## Future Improvements

### More Accurate Activity Tracking

One of the main things we would like to improve is the accuracy of editor activity and idle time tracking. This was something we spent quite a bit of time working on during development.

### Saving Reports from Different Sessions

We would like to give each report a unique file name using the date and time of the session. This would allow students to keep their previous reports and compare their progress over time.

### More Detailed Recommendations

We would like to improve the recommendations by taking more information into consideration instead of relying heavily on the amount of editing activity.

### Interactive Dashboard

Another improvement would be to add a dashboard where students could view their statistics while working in BlueJ instead of having to open the PDF report.

### Tracking Progress Over Time

It would be useful for students to compare their results from different coding sessions. This could help them see if they are making fewer compilation errors or improving the way they work over time.

### Additional Testing

If we had more time, we would like to test our plugin with more students, larger Java projects and different versions of BlueJ. We would also like to increase the test coverage for some parts of our code.

## Final Thoughts

Working on this project helped us realise that there is a lot more involved in tracking a student's coding activity than we originally thought.

Although there are still things we would like to improve, we are happy with what we were able to accomplish as a group within the time we had. We were able to meet the main objectives of our project while also learning a lot about developing, testing and debugging a BlueJ extension.