
This document outlines the basic process flow of the LTI Connector and the Tool Consumer’s processes. This document is not comprehensive; it merely serves to provide a general outline of the tasks in process.

### Adding a new consumer via index.php
* User submits valid Questionmark data (including username and password) to the LTI Connector via index.php.
* The information is passed to PerceptionSoap.php, and is tested by getAbout(), in order to determine the validity of the QMWISE data. 
* If the data is invalid, the user is notified that the data presented is invalid.
* User is redirected to consumer.php.
* The ‘correct’ QMWISE data is then passed to consumer.php, to be saved as a customer.
* User enters a profile name and the LTI Connector’s consumer secret (from LMS), user selects ‘Apply’.
* User can see the profile available through its profile name in the option above.

### User launches LTI Connector
* User enters launch.php; POST data is passed to LTI Connector from the LMS.
* POST data is interpreted in launch.php, session data is created.
* User is redirected to either student_nav.php or staff.php, depending on role of user. 

### Student launches LTI Connector
* User is redirected to student_nav.php.
* Page creates student object, verifies that the user and connection are valid.
* Participant is then created in QM, assigned to group according to course ID.
* If course ID is not found, the resource link ID is used.
* If group is not available, a group is created and the user is assigned to the group.
* Participant’s assessment data is then pulled and visualised (including number of attempts previously taken).
* User is shown student_nav view.

### Instructor launches LTI Connector
* User is redirected to staff.php.
* Page creates instructor object, verifies that the user and connection are valid.
* Instructor is then created in QM, assigned to group ownership according to course ID.
* If course ID is not found, the resource link ID is used.
* If group is not available, a group is created and the user is assigned to the group.
* Instructor is provided assessment details through QMWise, options are loaded from LTI’s database.
* Instructor is shown staff.php view.

### Student initiates an assessment
* Student is redirected to student.php.
* Student is verified as participant, provided a URL for the assessment.
* Student is redirected to assessment on Questionmark.

### Student completes an assessment
* The assessment is completed, and the LTI Connector's 'notify' process is alerted.
* The assessment is saved in the LTI Connector’s database in the results table.
* The assessment result is parsed and compared to other results taken by the participant. If the option selected is 'Send only the best option', and result is the best*, then:
   * 'Alert' the database table entry as used by the LMS.
   * Send the new outcome to the LMS.
    * Set the tag showing result previously used by the LMS as 0.

\* This option is dependent on which option was set by the Instructor. If the new result is more suitable for the LMS compared to the old result, then the process will continue.

### Instructor sets up the 'Multiple Results' option
* The instructor selects which result type to monitor, from 'Best' to 'Worst' to 'Newest' to 'Oldest'.
* The instructor saves the configuration for the resource link in the settings row in the context table.
* If the configuration is new, each 'assessment outcome set' completed by each participant is reevaluated.
* If the outcome response is different, the new outcome is sent to the LMS and updated accordingly.

### Retrieving coaching report
* The call is made on the LTI Connector, signalling that a coaching report is required.
* The result ID of the assessment currently stored on the LMS is pulled.
* The result ID is sent to Questionmark via SOAP call, and a coaching report URL is returned.
* The coaching report URL is made available in the UI for the participant.

### User is mapped into Questionmark
* User launches the LTI Connector with valid, unique user credentials.
* The LTI Connector passes the username and supplementary data to Questionmark.
* Participant is created in Questionmark, participant ID is returned to the LTI Connector.
* The LTI Connector identifies the group to attach the participant.
* If the group is not yet created for the participant, the group is created in Questionmark.
* The participant is attached to the group via SOAP call.

### Setting up the 'Assessment Limit' option
* The instructor selects how many attempts at an assessment the participant can take.
* The instructor saves the configuration for the resource link, saved in settings row in context table.

### Participant enters an assessment with maximum attempts taken
* The participant enters the LTI Connector.
* If the participant has reached the maximum number of attempts, the option to enter attempt is disabled.

