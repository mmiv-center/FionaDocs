#########################
Developer Documentation
#########################

**For:** Developers, system architects

Fiona has been developed in Bergen, Norway on behalf of the Helse Vest regional health authorities as a platform to organize exchange of medical data between the different health regions in Norway. Specifically, Fiona is supposed to enable the secure and high-quality exchange of medical images between research projects in Norway. Such data exchange is required for multi-center projects and for projects in which data processing is done outside the health region that collected the image data.

For such tasks Fiona is supposed to (i) provide tools that link image data across Fiona instances. (ii) Provide algorithms that can process image data across institutional borders and (iii) verify and ensure that data processing tasks leave data in a state suitable for further data exchange and analysis. 

Fiona is organized as a hierarchical system of applications that access common functionality and data processing services. Each application is build for a specific purpose and allows for access control and tracking of all user initiated actions. Any new application should use existing base services and work together with other applications. Its design should allow us to distribute such applications to any other Fiona instance.

Note: Inform us on any development you are starting. We would like to support such works if possible to enhance Fiona and make it easier for researchers to use the system. Here some information on the technology stack used in Fiona development. A successful Fiona project requires knowledge in medical image formats (DICOM standard), knowledge about general software development and handling of source code (git), knowledge about user interface design (frontend toolkit Bootstrap) and programming knowledge in JavaScript/ECMAScript and PHP (backend). Fiona is running on a Linux-based system and uses apache (web server software). Integration of AI tools for segmentation and classification require knowledge in container-based application development (docker).

************************
Setup a new application
************************

Start by copying an existing application that provides a similar user interface. Applications use Bootstrap for a consistent user interface design. Update the bootstrap version of your application to the latest version available on getbootstrap.com. Download all libraries as ESM modules or self contained javascript (min.js) files and add them to the applications /js/ directory. This step is required in case a Fiona installation is working without access to the internet. It is also considered useful to prevent external tracking of the use of these libraries.

All backend features on Fiona are exposed as paths that accept JSON for configuration and deliver data as JSON. These functions are written in php and they will check for local permissions of the current user based on session information.

To support the versioning in Fiona applications should not use the full path from the webserver root. Instead use relative path to refer to the application or other applications. You may also use path that can resolve to the latest version of fiona such as: "https://fiona.ihelse.net/?path=applications/MyApp". 

User permissions
=================

The permission framework on Fiona uses a role-based authorization with basic authentication. The application **User** provides access to this setup. Create a new set of permissions and a role for your application. Add the permissions to your role and assign the role to a test user.

Note: Fiona roles that start with "Project" are roles that are project specific. Such roles if assigned to a user will only allow access if the user has also access to the project.


************************
Adding Services to Fiona
************************

This document describes the integration of AI algorithms and custom processing services with Fiona. The goal is to support automated data analysis on demand without data exports outside of secured systems. Processing result can be more image data, or structured information like measurements stored in the :term:`Clinical Data Management System (CDMS: REDCap or Clara) <CDMS>`.

Configuration Example
=====================

Services can be specific to a project or work across projects. Lets assume a simple service that extracts information from a structured report (DaTQUANT Report) and adds them to the CDMS structured storage for the project.

.. code-block:: json

   {
     "Project": "MyProject",
     "Test Data": "PRJ-01-001, week01, NM (Nuclear Medicine data only)",
     "Algorithm Label in RPACS": "MyAlgorithm 2 REDCap",
     "AE Title": "MYALGORITHM"
   }

Integration Purpose
===================

Integration of AI algorithms and processing services with PACS Sectra/IDS7. Any non-trivial services should be implemented as ``docker`` containers. This will allow the services not to interfere with each other or with the host system. To start such a service from Sectra's Patient History window, send the selected data (right-click → ``Send to Teleradiology Destination...``) to processing. The results will automatically appear in the **CDMS**. Below are the integration steps for such a trivial setup.

Configuration Files
===================

We will use Fiona to host the service. Configuration files are located in:

``/var/www/html/fiona_v{current_version}/application/Workflow/php/``

- ``config.json``
- ``select_statements.json``

Integration with Sectra
========================

Integration with Sectra Healthcare Server application.

.. image:: ../_static/sectra_integration.png
   :alt: Integration into Sectra SectraHealthcareServer application

``config.json`` Configuration
==============================

Analysis of the ``config.json`` file:

Example stream configuration:

.. code-block:: json

   {
     "Streams": [
       {
         "log": "/home/processing/logs/Workflows_trigger_MYALGORITHM2REDCAP.log",
         "name": "MYALGORITHM",
         "description": "Extract RESULTS xml object from NM files processed by Xeleris",
         "trigger": {
           "AETitleCalled": "^MYALGORITHM$"
         },
         "trigger-study": [
           {
             "type": "exec",
             "cmd": [
               "echo",
               "triggered this service",
               "@StudyInstanceUID@",
               "@SeriesInstanceUID@",
               "@PATH@",
               "@WorkflowsFolder@",
               "@DESCRIPTION@"
             ]
           },
           {
             "type": "exec",
             "cmd": [
               "mkdir",
               "-p",
               "/tmp/site/proc/@StudyInstanceUID@"
             ]
           },
           {
             "type": "exec",
             "cmd": [
               "/home/processing/bin/extractDataFromAlgorithm.sh",
               "/tmp/site/archive/@StudyInstanceUID@"
             ]
           }
         ],
         "trigger-series": []
       }
     ]
   }

Here the extractDataFromAlgorithm.sh script (ommitted) will perform all the work of reading DICOM files in the provided location, extracting measures using dcmtk and of sending the resulting records to a CDMS project.


``select_statements.json`` Configuration
=========================================

Add an entry to ``select_statements.json`` (``/var/www/html/fiona_v{current_version}/application/Workflow/php/``) to make the input series selection as specific as possible. For example, if an AI is trained on a specific scanner, minimum age population and modality/sequence this check should contain all of these elements. Out of scope data will not be made available to the algorithm.

Example entry:

.. code-block:: json

   {
     "MYALGORITHM": {
       "select": "SELECT study FROM study WHERE series named \"everything\" has Modality regexp \"(NM)\"",
       "ROR_CONT_OPTIONS": "",
       "docker_image": "docker-my-algorithm:latest"
     }
   }

In this case we only have a check for the correct modality (nuclear medicine). Note that in general such a simple check is not sufficient for a clinical integration.


Sending Cases from PACS
=======================

After configuration, we can send exams from Sectra to the new Teleradiology Destination "MyAlgorithm 2 REDCap". Below is an example of sending an exam. Using the PACS interface the user can select one or multiple exams or a subset of series. The select statement above will be used to filter this setup further before it is provided to the algorithm in a research enabled directory structure including participant name / event name / DICOM study / DICOM series folders.  

.. image:: ../_static/sending_cases_sectra.png
   :alt: Sending cases to Teleradiology Destination


***********
Components
***********

#. :doc:`scripts/anonymizeAndSend` - Processes imaging studies, performs anonymization, and sends them to research PACS
#. :doc:`scripts/clearExports` - Removes old export files when storage reaches capacity thresholds
#. :doc:`scripts/clearOldFiles` - Removes old studies from ``/data/site/archive`` when disk usage exceeds 80%
#. :doc:`scripts/clearStaleLinks` - Removes broken symbolic links and empty directories from data structures
#. :doc:`scripts/createTransferRequests` - Generates transfer requests for studies that need anonymization and forwarding to research projects
#. :doc:`scripts/createTransferRequestsForProcessed` - Handles transfer requests for processed/derived imaging data from workstations back to research PACS
#. :doc:`scripts/createZipFileCmd` -  Creates anonymized ZIP archives for research data distribution
#. :doc:`scripts/cron` - Processes trigger-action pairs from JSON configuration files for event-driven automation
#. :doc:`scripts/detectStudyArrival` - Automatically detects newly arrived imaging studies in job directories and adds them to the assignment queue for processing
#. :doc:`scripts/duplicateStudies` - Copies a study from one project to another in research PACS with a new PatientID and new UIDs
#. :doc:`scripts/getAllPatients2` - Retrieves patient and study information from research PACS using findscu
#. :doc:`scripts/heartbeat` - Checks DICOM service responsiveness and restarts failed components
#. :doc:`scripts/parseAllPatients` - Parses patient data retrieved by getAllPatients2.sh and extracts study-level metadata for CDMS import
#. :doc:`scripts/populateAutoID` -  Generates automatic participant IDs for projects using pseudonymized identifiers
#. :doc:`scripts/populateIncoming` - Processes incoming DICOM studies and creates metadata records in the CDMS
#. :doc:`scripts/populateProjects` - Populates individual research project databases with distributed data
#. :doc:`scripts/processSingleFile3` - Extracts metadata from DICOM files and creates directory structures
#. :doc:`scripts/process_tiff` - Converts whole slide imaging (WSI) files to DICOM format for pathology processing
#. :doc:`scripts/pullStudyFromIDS7` - Retrieves one study from research PACS into a folder; shared helper used by Exports and Duplicate
#. :doc:`scripts/removeOldEntries` - Removes old entries from incoming data tracking files
#. :doc:`scripts/resendProject` - Handles re-transmission of studies when initial transfers fail or new data arrives
#. :doc:`scripts/runOneJob` - Processes containerized analysis jobs from job queue
#. :doc:`scripts/s2m` - Re-sends DICOM directories through the processing pipeline for re-classification
#. :doc:`scripts/sendFiles` - Uploads anonymized data to external research repositories via secure file transfer
#. :doc:`scripts/storectl` - Manages the main DICOM C-STORE receiver daemon
#. :doc:`scripts/whatIsInIDS7`- Catalogs all studies present in the research imaging database
#. :doc:`scripts/whatIsNotInIDS7`- Identifies and removes database entries for studies no longer in PACS


***************************
Folder and File structure
***************************

.. only:: html

    .. raw:: html

       <pre>
       /home/processing/
       |          └── bin/
       │               ├── <a href="scripts/anonymizeAndSend.html">anonymizeAndSend.py</a>
       │               ├── <a href="scripts/clearExports.html">clearExports.sh</a>
       │               ├── <a href="scripts/clearOldFiles.html">clearOldFiles.sh</a>
       │               ├── <a href="scripts/clearStaleLinks.html">clearStaleLinks.sh</a>
       │               ├── <a href="scripts/createTransferRequestsForProcessed.html">createTransferRequestsForProcessed.py</a>
       │               ├── <a href="scripts/createTransferRequests.html">createTransferRequests.py</a>
       │               ├── <a href="scripts/populateAutoID.html">populateAutoID.py</a>
       │               ├── <a href="scripts/populateIncoming.html">populateIncoming.py</a>
       │               ├── <a href="scripts/populateProjects.html">populateProjects.py</a>
       │               └── utils/
       │                      ├── <a href="scripts/getAllPatients2.html">getAllPatients2.sh</a>
       │                      ├── <a href="scripts/parseAllPatients.html">parseAllPatients.sh</a>
       │                      ├── <a href="scripts/resendProject.html">resendProject.py</a>
       │                      ├── <a href="scripts/whatIsInIDS7.html">whatIsInIDS7.py</a>
       │                      └── <a href="scripts/whatIsNotInIDS7.html">whatIsNotInIDS7.py</a>
       │
       /var/
         └── www/
              └── html/
                    └── fiona_{current_version}/
                           ├── applications/
                           │          ├── Assign/
                           │          │     └── php
                           |          |          └──<a href="scripts/removeOldEntries.html">removeOldEntries.sh</a>
                           │          ├── Attach/
                           │          │     └── <a href="scripts/process_tiff.html">process_tiff.sh</a>
                           │          ├── Duplicate/
                           │          │     └── php
                           |          |          └──<a href="scripts/duplicateStudies.html">duplicateStudies.php</a>
                           │          ├── Exports/
                           │          │     └── php
                           |          |          ├──<a href="scripts/createZipFileCmd.html">createZipFileCmd.php</a>
                           |          |          └──<a href="scripts/pullStudyFromIDS7.html">pullStudyFromIDS7.sh</a>
                           │          ├── User/
                           │          │     └── asttt/
                           │          │            └── code/
                           │          │                  └── <a href="scripts/cron.html">cron.sh</a>
                           │          └── Workflows/
                           │                 └──php
                           |                    └── <a href="scripts/runOneJob.html">runOneJob.sh</a>
                           │
                           └── server/
                                  ├── bin/
                                  |    ├── <a href="scripts/detectStudyArrival.html">detectStudyArrival.sh</a>
                                  |    ├── <a href="scripts/heartbeat.html">heartbeat.sh</a>
                                  |    ├── <a href="scripts/processSingleFile3.html">processSingleFile3.py</a>
                                  |    ├── <a href="scripts/sendFiles.html">sendFiles.sh</a>
                                  |    └── <a href="scripts/storectl.html">storectl.sh</a>
                                  |
                                  └── utils/
                                        └── <a href="scripts/s2m.html">s2m.sh</a>

       </pre>




.. only:: latex

    .. code-block:: html

       /home/processing/
       |          └── bin/
       │               ├── anonymizeAndSend.py
       │               ├── clearExports.sh
       │               ├── clearOldFiles.sh
       │               ├── clearStaleLinks.sh
       │               ├── createTransferRequestsForProcessed.py
       │               ├── createTransferRequests.py
       │               ├── populateAutoID.py
       │               ├── populateIncoming.py
       │               ├── populateProjects.py
       │               └── utils/
       │                      ├── getAllPatients2.sh
       │                      ├── parseAllPatients.sh
       │                      ├── resendProject.py
       │                      ├── whatIsInIDS7.py
       │                      └── whatIsNotInIDS7.py
       │
       /var/
         └── www/
              └── html/
                    └── fiona_{current_version}/
                           ├── applications/
                           │          ├── Assign/
                           │          │     └── php
                           |          |          └── removeOldEntries.sh
                           │          ├── Attach/
                           │          │     └── process_tiff.sh
                           │          ├── Duplicate/
                           │          │     └── php
                           |          |          └── duplicateStudies.php
                           │          ├── Exports/
                           │          │     └── php
                           |          |          ├── createZipFileCmd.php
                           |          |          └── pullStudyFromIDS7.sh
                           │          ├── User/
                           │          │     └── asttt/
                           │          │            └── code/
                           │          │                  └── cron.sh
                           │          └── Workflows/
                           │                 └──php
                           |                    └── runOneJob.sh
                           │
                           └── server/
                                  ├── bin/
                                  |    ├── detectStudyArrival.sh
                                  |    ├── heartbeat.sh
                                  |    ├── processSingleFile3.py
                                  |    ├── sendFiles.sh
                                  |    └── storectl.sh
                                  |
                                  └── utils/
                                        └── s2m.sh



.. only:: latex

    .. toctree::
       :maxdepth: 2
       :hidden:

       scripts/anonymizeAndSend
       scripts/clearExports
       scripts/clearOldFiles
       scripts/clearStaleLinks
       scripts/createTransferRequests
       scripts/createTransferRequestsForProcessed
       scripts/createZipFileCmd
       scripts/cron
       scripts/detectStudyArrival
       scripts/duplicateStudies
       scripts/getAllPatients2
       scripts/heartbeat
       scripts/parseAllPatients
       scripts/populateAutoID
       scripts/populateIncoming
       scripts/populateProjects
       scripts/processSingleFile3
       scripts/process_tiff
       scripts/pullStudyFromIDS7
       scripts/removeOldEntries
       scripts/resendProject
       scripts/runOneJob
       scripts/s2m
       scripts/sendFiles
       scripts/storectl
       scripts/whatIsInIDS7
       scripts/whatIsNotInIDS7
