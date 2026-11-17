COMP3607 DESIGN EVAL.

Code snippets
Observer Pattern in TelemetryCollecter.java
 
<img width="1025" height="362" alt="Screenshot 2026-11-17 151303" src="https://github.com/user-attachments/assets/c45c8c34-0ca9-4f90-a45e-1545121e0fd4" />

Observer Application: The TelemetryCollector uses a CopyOnWriteArrayList for observers, this is a thread-safe choice, ensuring that if an observer is added or removed while events are being processed, there won't be a ConcurrentModificationException. Crucial for a system where editor tracking and compilation events might happen on different threads.

Strategy Pattern in ReportStraegy.java and PdfReportGenerator.java
 
<img width="1003" height="162" alt="Screenshot 2026-11-17 151517" src="https://github.com/user-attachments/assets/daf91712-3526-40d1-8bbe-04cd42e439ba" />
<img width="1060" height="140" alt="Screenshot 2026-11-17 151555" src="https://github.com/user-attachments/assets/eee08295-0d9f-4c81-94b7-f9bc80c19186" />

 
Strategy Application: The PdfReportGenerator is a massive class containing complex PDFBox logic and by implementing ReportStrategy, the complexity is hidden behind a single generate() method, allowing the BlueJ extension to call reportStrategy.generate without knowing it is dealing with PDFs.

Template method pattern in Data Exporter.java and JsonExporter.java
 
 
<img width="1152" height="265" alt="Screenshot 2026-11-17 151741" src="https://github.com/user-attachments/assets/d073cc88-acf2-476f-9519-67c3df51b6ca" />
<img width="971" height="262" alt="Screenshot 2026-11-17 151823" src="https://github.com/user-attachments/assets/4d1bb3aa-fb65-4ddf-96d3-85fbd6f47b13" />


Template Method Application: The DataExporter.export() method is marked final, strictly enforcing the algorithm's structure (validate → format → save → post-process) and prevents subclasses (like JsonExporter) from altering the sequence of steps, adhering to the open/closed principle.

Factory Pattern in EventFactory.java
<img width="940" height="168" alt="image" src="https://github.com/user-attachments/assets/e879ab49-28a0-4fb4-8590-75f6f90903cc" />

 
Factory Pattern Application: Every event needs System.currentTimeMillis() injected. The factory guarantees this cannot be forgotten. The ExecutionTelemetryEvent constructor has 8 parameters (two overloads), so the factory hides that complexity. If a constructor signature changes, only this class is edited.





Links for methods,classes and fields
•	Class Hierarchy: PdfReportGenerator and SummaryReport implement ReportStrategy.

•	Class Hierarchy: JsonExporter extends DataExporter.

•	Dependency: BlueJAnalyticsExtension depends on TelemetryCollector (calls INSTANCE.onEvent).
 
•	Dependency: PdfReportGenerator depends on ReportDataAggregator (instantiates to get metrics).

•	Method Dependency: TelemetryAnalyzer.compileSuccessRate() is invoked via ReportDataAggregator.successRate which is used by PdfReportGenerator.writeRecommendations.

•	Field Dependency: BlueJAnalyticsExtension uses the EventFactory static methods to create events before passing them to the TelemetryCollector.



Benefits of using patterns:
•	Observer (TelemetryCollector): Primary benefit is loose coupling; the BlueJAnalyticsExtension (which generates events) does not need to know about PdfReportGenerator or JsonExporter. It only knows about TelemetryCollector. This makes it trivial to add new features (e.g., a live graph) by just implementing TelemetryObserver and registering it without touching the extension code.

•	Strategy (ReportStrategy): Enables the Open/Closed Principle, if the requirements change and a CsvReportGenerator is needed, it can be added without modifying the BlueJAnalyticsExtension or the ReportDataAggregator. The system is open for extension but closed for modification.

•	Template Method (DataExporter): This enforces code reuse and consistency, the validation and post processing steps are written once in the abstract class. Subclasses only worry about the specific formatting (JSON vs. XML). It guarantees that every export is validated before being saved.

•	Facade (ReportDataAggregator): Simplifies the interface for the report generators. Instead of PdfReportGenerator needing to filter through a list of TelemetryEvent objects and perform calculations, it calls agg.successRate() reducing the complexity of the report generation classes and making them easier to test.



