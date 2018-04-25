<b> -- Studies and jobs page -- </b> <br>

In this page the user access to a list where all the studies and jobs saved in the database are shown. <br>
The data is displayed using GET method through the REST API. The code can be seen within the folder called __app_api__ and also in the __app_server__ one. 

In this page the user can still see the upper navigation menu and the defaul footer.

At the bottom on the page content, a link can be seen. It leads to another page where the user can add some new studies or jobs to the database. 

[[https://github.com/patriciaverah/DeployToAzure/blob/master/public/images/studiesandjobs-page.PNG|alt=studies-and-jobs-page]]

<b> -- Studies and jobs addition page -- </b> <br>

In this page the user access a form where he/she can add more data into the MLab database through the POST method used in the web page code. The code can be found within the folder __app_server__, in the file called __ctrlStudiesAndJobs.js__.

In this form the only information needed is:

* __Category:__ if it is a study or a work field. 
* __Year:__ when did it happen - it can also be a period of time (for example: 2014-2018).
* __What study or job:__ The name of the couse/study and where or the job and the company.

[[https://github.com/patriciaverah/DeployToAzure/blob/master/public/images/addition-page.PNG|alt=addition-page]]