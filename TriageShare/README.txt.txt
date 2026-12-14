HOSPITAL PATIENT PRIORITIZATION SYSTEM (package triage;)
User Guide & Quick-Start Instructions
==================================================

1. DOWNLOAD & EXTRACT THE PACKAGE
---------------------------------
- Download TriageShare.zip from the shared download link and save it to a
  local folder on your Windows PC (for example, Downloads or Desktop).
- Right-click TriageShare.zip and choose "Extract All..." to unzip the folder
  to a normal directory (such as C:\TriageShare).
- Do not run the application directly from inside a compressed (.zip) view;
  make sure run.bat and PatientTriageApp.jar are in the same extracted folder.

2. LAUNCH THE APPLICATION
-----------------------
- Open the extracted TriageShare folder.
- Double-click run.bat to start the Hospital Patient Prioritization System.

3. USING THE TRIAGE SYSTEM (5-OPTION MENU)
------------------------------------------
Once the application opens, use the menu to manage patient triage:
- 1. Create: Register a new patient using a unique, anonymized Patient ID
  (no personal names or PII), an ESI level (1 to 5), and a vital signs
  severity score (0 to 20).
- 2. Read: View the ranked active priority queue (with #1 NEXT highlighted),
  elapsed wait times, [ALERT: REASSESS] flags, and completed patient history.
- 3. Update: Reassess an active patient's ESI level, vitals score, or
  clinical override status and re-index the queue.
- 4. Delete: Complete care for an active patient with a 2-step confirmation
  and move the record into the Completed Patient History Log.
- 5. Exit: Close the application cleanly.

4. TROUBLESHOOTING
----------------
- "java is not recognized" or window closes immediately:
  Install a Java Runtime Environment or JDK (Java 17 or newer recommended),
  reopen File Explorer or Command Prompt, and double-click run.bat again.
- Inspecting console messages:
  Open Command Prompt (cmd) inside the extracted TriageShare folder and run:
    run.bat
  or:
    java -jar PatientTriageApp.jar

5. CLINICAL NOTE
----------------
- Records use anonymized Patient IDs rather than personally identifiable
  information.
- The supplemental physiological vitals severity score (0-20) supports
  prioritization and tie-breaking within this system and does not replace
  official clinical triage standards or medical judgment.