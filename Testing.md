### Testing

### User Roles :
1. Student
2. Recruiter
3. Admin
4. Anonymous

## User to Domain Objects
### Use Case 1: Users can search for job postings

i) After a student/recruiter logs in, he can search for jobs. A recruiter can search for new jobs posted by the API and will make them available for students. 
ii) A student will the see this job and if he is interested he will click on apply button to apply for the job

### Use Case 2: Recruiter can Add/Update/Delete his job postings
After a recruiter searches for all available jobs by keywords or country or skill, he can add them to his postings, can update his existing postings or can delete them.

### Use Case 3: Student can view all the Job Postings he has applied for
A student can view all his job applications, and also it's status, like if he is accepted, rejected or his application is still pending

### Use Case 4: Student can create and update his resume
A student can fill in the fields of the resume page to create his resume. This resume will be visible to a recruiter when he applies for his job postings

### Use Case 5 : Recruiter can see all his job postings

## User to User

### Use Case 6 : Recruiter can see all the Students who applied for his job postings
A recruiter can see a list of all students who applied for his particular posting. He can also view their resumes and what is the status of the application (where he is accepted, rejected or decision is pending)

### Use Case 7 : Recruiter can accept/reject ccandidates
After seeing the resumes of all students, a recruiter can decide whether to hire or reject a particular candidate.


## Anonymous User :
An anonymous user can only search for available job postings by keyword. He will see a list of results. In order to apply he must login / signup

## Admin
An admin can see all users, he also create update and delete users
An Admin can view all job postings and can delete a job posting if he feels it is inappropriate

## API Testing

API used : Dice API

To search jobs type in your job requirements in the text box (eg Java Developer) and click submit you will get the latest posted jobs matching your search. You can also type the location where you are searching jobs (eg Boston) in the search box to see jobs available in Boston

Basically this API will mainly search jobs for you based on text key words, location of job or skills required

http://honap-akshay-webdev.herokuapp.com/project/#/

API Documentation http://www.dice.com/common/content/util/apidoc/jobsearch.html