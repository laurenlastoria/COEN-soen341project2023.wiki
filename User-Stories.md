The user stories implemented in each sprint will be presented below.

# Sprint 1 User Stories
1. As a user I would like to have an account to manage my job applications
2. As a user I would like to filter the jobs by industry/field/requirement
3. As a user I would like to have a favorites section to save the job applications
4. As a user I would like to upload my cover letters and resumes to my profile

# Sprint 2 User Stories
1. As a student user, I want to be able to browse for available postings to apply for internships. 
2. As an employer user, I want to be able to create postings to look for potential candidates. 
3. As a student user, I want to be able to  manage my profile to facilitate my application process.

## 1. As a student user, I want to be able to browse for available postings to apply for internships
**User story point estimation: 3**

The implementation involves developing a proper user interface to accommodate the search for postings, as well as integrating a database to store and retrieve them while the user researches. The user interface should be intuitive, and the backend should be able to contain a large number of postings. Hence, there is a certain dependency on the tasks as the server must handle the user requests by using the database.

**Risks**
1. Job postings not well organized  

**Probability:** Medium

**Impact:** High (It could be challenging for students to navigate the website, making the process of looking for postings harder)

**Countermeasures:**
* Implement a CLEAR interface (Well-structured and easy to understand) with relevant and useful filters (to improve efficiency) 
* Have function that reviews the job posting to ensure the core quality (Such as verifying that the job is in the correct category)

2. Platform having technical issues

**Probability:** High

**Impact:** High (User won't be able to access to the main core feature of the website)

**Countermeasures:**
* Have regular testing and maintenance to identify bugs that could happen.
* Have a backup server to allow the student to still have access to the job postings

## 2. As an employer user, I want to be able to create postings to look for potential candidates.
**User story point estimation: 3**

The implementation involves the creation of new job postings and managing them. In fact, the implementation requires a user interface, that is well organized and easy to fill for creating postings and a database to store and modify these postings. Hence, the tasks required for this user story have a high dependency on each other as they have to be connected to the same database.

**Risks**
1. Irrelevant or unqualified applications  

**Probability:** High

**Impact:** Medium (wastes the employers time and delays the hiring process)

**Countermeasures:**
* Implement a pre-screening process that could ask the student to complete a questionnaire to ensure they are qualified for the job. 
* Make sure the featured requirements for the job posting are clear and visible to applicant (the qualifications and responsibilities)


## 3. As a student user, I want to be able to manage my profile to facilitate my application process.
**User story point estimation: 5**

The implementation involves creating a proper user interface, a database to store and retrieve the user’s profile, an “uploading document” feature, and an external system, such as keeping track of the status of their submitted applications. Hence, the task requires more effort as the system needs to link the proper data to the proper user, as well as managing and retrieve the information

**Risks**
1. Concerns for privacy and security  

**Probability:** Medium

**Impact:** High (The student may not trust the website to withstand their job hunt)

**Countermeasures:**
* Have a privacy and security policy written in the main login page
* Have security measure to protect the user's personal information (encryption)

2. User interface may be confusing

**Probability:** High

**Impact:** Medium (Student may find it hard to use which is not time efficient)

**Countermeasures:**
* Have a user guide to help new users navigate the website.
* Conduct tests before actually launching the website to identify interface problems






# Sprint 3 User Stories
1. As a student, I want to be able to apply to job postings created by employers and receive notifications if the employer selects me for an interview.
2. As an employer, I want to be able to select the perfect candidate from the applicants on a specific posting.
3. As an employer, I want to be able to update company and posting information.
4. As a student, I want to be able to update my education, skills, location, etc. 

## 1. As a student, I want to be able to apply to job postings created by employers and receive notifications if the employer selects me for an interview.
**User story point estimation: 5** 

The implementation requires a user interface that allows students to apply to postings, a database that stores their uploaded documents, and a feature to keep track of the status of each application. The creation of the interface and the status feature can both be straightforward but will need a moderate level of effort in back-end and front-end coding implementation. As for the database, it will need to be able to store documents (instead of inputs), which can be also challenging. Hence, those tasks have a high dependency on each other as the system needs to link the proper data to the proper student user, as well as retrieve the documents.

Tasks 
-	Create an interface that allows student to apply to job postings created by employers.
-	Create a database to store the student uploaded CVs and Cover letters.
-	Implement a feature that allows student to track the status of their application (for instance, selection for interview).

**Risks**
1. Technical issues that can cause delays on the status feature. 

**Probability:** Medium

**Impact:** High (Student might not be updated on time for an interview, causing to miss their spot)

**Countermeasures:**
1)	Regular system updates to ensure that the status is up to date.
2)	Implement an automated notification on any changes of the job application status via sms or mail.

## 2. As an employer, I want to be able to select the perfect candidate from the applicants on a specific posting.
**User story point estimation: 7**

This involves creating a user interface, a database, and a notification system. The creation of the interface will need both back-end and front-end coding in the system. As for the database, it will require to store the attributes and retrieve them. Thus, those tasks has a high dependency on each other as the system needs to link the proper data to the proper employer user, as well as managing and retrieve the information. In additional, the implementation of the notification system could be challenging as it requires implementing an external system service.

Tasks
-	Create an interface that allows employers to add and manage job postings.
-	Create a structured interface that allows employers to post and modify postings in the system with input fields.
-	Create a database to store job postings with the following attributes:
o	Company name
o	Id of positing
o	Industry type
o	Information on the position
o	Location of the job
o	Position name
o	Salary 
-	Implement a notification system to inform the employer of a new candidate submission. 

**Risks**
1. Loss of data; Risk of losing data if the system doesn’t have the proper security measures (Hacking, etc).

**Probability:** High

**Impact:** High (Employer might lose all students application/job postings) 

**Countermeasures:**
1)	Implement a function that ensures only authorized people can access the systems and the data.
2)	Do regular security checking to identify potential vulnerabilities in the system.

## 3. As an employer, I want to be able to update company and posting information.
**User story point estimation: 4**

The implementation involves the creation of new job postings and updating them and being able to update company info within their profile. In fact, the implementation requires a user interface, that is well organized and easy to fill for creating postings and a database to store and modify these postings. Hence, the tasks required for this user story have a high dependency on each other as they have to be connected to the same database.

**Risks**
1. Irrelevant or unqualified applications  

**Probability:** High

**Impact:** Medium (wastes the employers time and delays the hiring process)

**Countermeasures:**
-  Implement a pre-screening process that could ask the student to complete a questionnaire to ensure they are qualified for the job. 
-  Make sure the featured requirements for the job posting are clear and visible to applicant (the qualifications and responsibilities)

## 4. As a student, I want to be able to update my education, skills, location, etc.
**User story point estimation: 5**

The implementation involves a user interface, a database to store the user’s profile, an “uploading document” feature, and an external system, such as keeping track of the status of their submitted applications. Hence, the task requires more effort as the system needs to link the proper data to the proper user, as well as managing and retrieving the information

**Risks**
1. Data may get saved incorrectly  

**Probability:** Medium

**Impact:** High (The student may not trust the website to withstand their job hunt)

**Countermeasures:**
-  Have error checks in the backend code to prevent faulty data being saved to the database

2. User interface may be confusing

**Probability:** High

**Impact:** Medium (Student may find it hard to use which is not time efficient)

**Countermeasures:**
* Have a user guide to help new users navigate the website.
* Conduct tests before actually launching the website to identify interface problems

# Sprint 4 User Stories
1. As a student I want to be able to keep track of all my applications from my profile page.
2. As a student, I want to be able to favourite certain postings so that I can review them at a later time.
3. As an employer, if I want to delete one of my postings, it must be deleted from every instance where it's displayed.

## 1. As a student I want to be able to keep track of all my applications from my profile page.
**User story point estimation: 7**

The implementation of this user story is complex because it requires a user interface, a new database table to hold all of the applications made by all students users, and must also prevent student users from applying to the same posting more than once. Furthermore, it must also keep track of the status of the application to then notify the student user if they have been selected for an interview. For these reasons, the tasks involved in this user story are more demanding. 

**Risks**
1. Student may not see their notification  

**Probability:** Medium

**Impact:** High (If the student does not check their dashboard frequently, they will not be notified that they have been selected for an interview)

**Countermeasures:**
-  Implement a notification that will send a message to the student user via email when they have been selected for an interview

2. May not know how to retrieve their applications list from the profile page

**Probability:** Medium

**Impact:** High (Student may not want to utilize our website since they cannot find the list of applications they have made and they will not be able to keep track of all the applications their making on the website)

**Countermeasures:**
- Upon Login, implement a tutorial on where everything can be found on the website
- Make the Dashboard dropdown menu (which is where the applications list page is found) more evident to the user


## 2. As a student, I want to be able to favourite certain postings so that I can review them at a later time.
**User story point estimation: 7**

The implementation of this user story is very similar to the applications list described in user story #1. The implementation requires a user interface, a new table in the database to hold all of the favourited postings by every student user, and finally must also remove entries from this table when a student user decides to remove a posting from their favourite list.  There are several tasks required to complete this user story, hence the story point estimation the team has provided.

**Risks**
1. Postings may get removed incorrectly  

**Probability:** Low

**Impact:** Medium (The student will still see the posting in their favourite list)

**Countermeasures:**
-  Have error checks in the backend code to prevent faulty data being saved to the database

2. May be difficult to find the favourites list

**Probability:** Medium

**Impact:** High (Students may not want to use the website if they cannot find what they are looking for)

**Countermeasures:**
- Make the Favourites list page more apparent on the profile page as opposed to it being a drop-down menu in the navigation bar
- After creating an account and logging in, take the user through a mini tour of the website for easy accessibility to certain features

## 3. As an employer, if I want to delete one of my postings, it must be deleted from every instance where it's displayed.
**User story point estimation: 6**

The implementation of this user story required a user interface where the employer can easily find their list of postings and remove the ones that are no longer valid or no longer available. It also requires access to the "applications", "favourites", and "postings" table in the database so that when the posting is removed by the employer, it is removed everywhere it can be displayed. The user story in question requires retrieving information from several databases and removing specific entries from each table and has been assigned a story point accordingly.

**Risks**
1. Posting may not be deleted everywhere (if there are several users that have favourites a particular posting, if that posting is deleted, it may not delete all the rows associated to this posting)  

**Probability:** Medium

**Impact:** High (The student will still be able to access this posting when in reality it is no longer available)

**Countermeasures:**
-  Have error checks in the backend code to prevent faulty data being saved to the database

2. List of postings may not update properly after deleting a posting

**Probability:** Low

**Impact:** Medium (Employer will still be able to see the posting they deemed unnecessary)

**Countermeasures:**
- Implement error codes to ensure that the queries used to remove the posting everywhere in the database is working as expected


