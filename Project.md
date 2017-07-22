# Welcome to the honap-akshay-webdev. 
# Project Description
 This is going to be a MEAN (MongoDb, Express.js, AngularJs, Node.js) stack web Application for a job portal (Just like LinkedIn or Indeed). Here all anonymous can view all the possible job postings for all the companies. Student users will need to register and then login to apply for those job postings. Students can also write a review/ comment on the company.
 
A Recruiter will need to login /register, then he can make a job posting for a company. Job postings can have many different categories like (full-time/part-time), field of study (software dev, supply chain) etc. A recruiter can also view a student's profile/ resume if he has applied for the job.

 A company will just hire/manage recruiters who make postings for their company.
   

# Domain Objects
1) Job Posting
2) Categories of job Postings
3) Reviews about Company/ Job Posting
4) Student's Resume (visible only to recruiter)


# Human Users
1) Student
2) Recruiter
3) Company

# Relationships
$ User to User
1) Student - One student can connect with many recruiters and view many companies

2) Recruiter - A recruiter can see profiles of other recruiters working in his company and all students who have applied for a job in his company

3) Company - A company can view only it's own recruiters

$ User to Domain Objects