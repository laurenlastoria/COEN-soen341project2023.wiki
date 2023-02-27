# As a student user, I want to be able to browse for available postings to apply for internships
## **User story point estimation: 3**
The implementation involves developing a proper user interface to accommodate the search for postings, as well as integrating a database to store and retrieve them while the user looks it up. The user interface should be intuitive, and the backend should be able to contain a large number of postings. Hence, there is a certain dependency on the tasks as the server must handle the user requests by using the database.

## **Risks**
### 1. Job postings not well organized  
**Probability:**
Medium

**Impact:**
High (It could be challenging for students to navigate through the website, making the process of looking for postings harder)

**Countermeasures:**
* Implement a CLEAR interface (Well-structured and easy to understand) with relevant and useful filters (to Improve efficiency) 
* Have function that reviews the job posting to ensure the core quality (Such as verifying that the job is in the correct category)




### 2. Platform having technical issues
**Probability:**
High

**Impact:**
High (User won't be able to access to the main core feature of the website)

**Countermeasures:**
* Have regular testing + maintenance to identify bugs that could happen.
* Have a backup server to allow the student to still have access to the job postings




