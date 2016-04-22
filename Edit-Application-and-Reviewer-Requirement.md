# Hello everybody, In this wiki page you will learn about the functionalities that I have added unto my bramch editAppAndReviewerReq.
There were two functionalities that I tackled which were edit application, that is a user who has a saved application should be able to edit thier application and the other functionality was the Reviewer side functionality. The reviewer side functionalities was essentially three fold, the reviewer should be able to view the completed application of the applicant, make a judgement and be able to give feedback on the application. 
On the edit application functionality, there are 4 files which accomplish. 
   form.php- This Houses the form of the the application and loads with appid, if the application id is not present then then an error is displayed.
   saveApplicationAjax.js- This is the javascript file that contains the ajax elements needed for the asynchornous capability. This file in turn calls the ajaxFormSubmit.php
   ajaxFormSubmit.php- This contains the php code needed to make the entries into the database. This file get passed details of the form from the ajax call. the details are broken down and passed to editAppFunction
   editAppFunction- This final php page contains the editApp and uploadfiles fucntions which sends the details of the application to the database.

The next functionalty is that for the Reviewer. The reviewer has the reviewerHomepage.php which show him/her all the completed applications which have been submitted in a table. Upon clicking view application they are taken to the viewCompleteApp.php page.
   viewCompleteApp.php shows all the 

