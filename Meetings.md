---
# Week 2 Tues
| Date | Start | Length 
| --- | --- | --- |
| Feb 1 2022 | 6:00pm CST |  50 Min

## Goals of the meeting:
### Introductions  
(+ Preferred area of development or area of experience from Soft Eng 1)  
Every person working full-stack. 
### Technologies  
(Discuss DBMS options in particular)  
**Vue**, because it's marked as an easy framework, and some of us have experience with it.  
**Java Spring**, because everyone has some experience with Java.  
**MySQL**, because everyone has at least a passing familiarity with SQL.
### Feature ideation 
1. Comments (Essay)
1. Tags 
1. rating on books as they pertain to genres 
1. Spoiler tags (maybe markdown in comments)
1. Anonymous (We'll try to do this)  
  -> optionally make an account (guest account)
1. Overall ratings
1. Link to amazon page  
  -> maybe manually approved link to seller.
1. User roles (Author accounts, Ratings on reviewers, then highlight high quality reviewers.)


### Core Features
Anonymous book review site  
User roles  
Comments (markdown in comments)  
Book Submitting  

## Further out goals:
* **User Stories**  
* **Project Vision** 

## Misc:
Careful about educational text 

---
# Week 2 Thurs
| Date | Start | Length 
| --- | --- | --- |
| Feb 3 2022 | 5:00pm CST | 30 Min

## Goals of the meeting:
* Review criteria for first sprint

Most of the first sprint stuff is done.   
We are going to wait until after the TA meeting to discuss project vision and user stories.  
Regular meetings on **Tuesday 6PM** and **Thursday 5PM.**  

---
# Week 2 TA Meeting
| Date | Start | Length 
| --- | --- | --- |
| Feb 4 2022 | 9 AM CST | 15 Min

Consider what we will do on each sprint  
Mongo DB to enable comments   
Consider:  
1. Book club events 

---
# Week 3 Tues
| Date | Start | Length 
| --- | --- | --- |
| Feb 8 2022 | 6 PM CST | 65 Min

## Meeting goals:  
1. Generate user stories. (not sure how many yet)  
2. Create vision statement.  
3. Settle on a metric for performance, even if it's kinda phony.

### User Stories
### Feature List for Reference
- Anonymous book reviews  
- User roles  
- Comments (markdown in comments)  
- Book Submitting  
### Stories
As a user, I need to read reviews for a book.    
As a user, I need to read comments for a review.    
As a user, I need to create reviews for a book.  
- As a user, I need to be able to post a review for a book with an User ID
- As a user, I need to be able to post a review for a book without a User ID
- As a user, I need to be able to post a review for a book with an User ID anonymously 
- As a user, I need to be able to submit.
- As a user, I need to be able to autofill the submit form using ISBN. 

As a user, I need to create comments for a review.  
- As a user, I need to be able to post a comment for a review with an User ID
- As a user, I need to be able to post a comment for a review without a User ID
- As a user, I need to be able to post a comment for a review with an User ID anonymously
- As a user, I need to be able to post a review using spoiler tags.

As a user, I need to be able to submit upvotes & downvotes on reviews.  

As a user, I need to be able to create a rating for a book  
- As a user, I need to be able to generally rate a book.
- As a user, I need to be able to rate a book as a specific genre.

As a user, I need to be able to search for book.  

As an author, I need to have special actions related to my books.  
- As an author, would like to be able to set an official description for a book.
- As an author, would like to be able to set an official genre for a book.

As a professional journalist, I need to have review highlighting   
- As a professional journalist, I need to have a tag next to my name on my reviews.
- As a professional journalist, I need to have my reviews displayed first.

### Vision statement
**Who is it for**  
- People who like reading - readers - book enthusiasts (to find new books)  
- Authors who want honest opinion  
- Professional journalists who want to review guilty pleasures.  
**What is its purpose**  
- Write reviews  
- Share honest opinions  
- Discover new books  
- Discover opinions on mainstream books  
**When would someone use it (Not sure if this one is necessary)**  
- When you want to find a new book  
- Author want to find out how their book is doing  
- Help inform purchasing decisions  
- When people want to share opinion  
- When people want to share hot takes  
**Where is it available**  
- Online.  
- Desktop browser, no commitment to phones .... Yet  
**Why is it a product**  
- Give a place to find honest opinions and discover books by genre.  
- A place to go to write a review for a book not as a product but as a story.   
- Review independently from mainstream opinions.   
**How does it serve it's purpose**  
- By Offering an anonymous way to post opinions on books.  
### Performance Metric
- 10 requests per second
### API details
https://developers.google.com/books/docs/v1/using#intro  

### Misc  
Future feature:
- Recommendations based on similar book reviews
- Homepage with top reviewed based on genre
- General top ratings 
https://docs.google.com/document/d/1vclCp0c5-iWobSbIVXaWmLY_4VwgUSx3tfHnuqbQrdk/edit?usp=sharing

---
# Week 3 Thurs
| Date | Start | Length 
| --- | --- | --- |
| Feb 10 2022 | 5 PM CST | 65 Min

## Meeting goals:
- Review sprint 1 and proposal to find anything that we missed.

sprint 1:
- Setup milestones
- Finish adding user stories as issues
- Add story points to user stories
- Add approximated difficulties to user stories
- Assigning user stories to people

Proposal:
- Double check 


---
# Week 4 Monday
| Date | Start | Length 
| --- | --- | --- |
| Feb 14 2022 | 5 PM CST | 35 Min

## Meeting goals:
Presentation
- Single presenter
- Edit notes then post later tonight.
- Submit after peer review.


---
# Week 4 Thursday
| Date | Start | Length 
|---|---|---|
|Feb 17 2022| 5 PM CST | 50 Min


## Meeting goals:
- Dev tasks
- Assigning work
- Standards 

Branch off main and pull back into main

Feature 1: 
Book submitting 
Book Reviews

---
# Week 5 Tuesday
| Date | Start | Length 
|---|---|---|
|Feb 22 2022| 6 PM CST | 60 Min


## Meeting goals:  
- Assign someone to look into Continuous integration (Jenkins or equivalent) 
- Assign someone to look into deployment environment setup (AWS or equivalent) (This feels like it goes hand in hand with the previous task)  
- System setup update (what can we work on now?)  
- testing plan via template on Thursday or next week.

Luke's absent contribution:
- I can look into the CI stuff if no-one else wants to, the same goes for the cloud environment setup.
- Vue is fully operational and runs successfully. If anyone would like a hand with their setup, let me know.
- For the last point, just keep a look out for good places to test as you write them.

Things discussed during the meeting:
- Gurtej will look into the CI and deployment environment.
- Antony will make a doc file for the testing plan so that everyone can contribute.
- Tasks to do next: class diagram, anonymous posting, write reviews and rate books (2 core features 50%). 
- Posting as guests should be a low priority task.
- We will focus on posting anonymously with an account as a high priority.
- Gurtej and Long tested the backend on their PCs.

---
# Week 5 Thursday
| Date | Start | Length 
|---|---|---|
|Feb 24 2022| 5 PM CST | 60 Min

## Meeting Goals
Jenkins CI Update  
Dev task review  
MongoDB update  
Class diagram review  
UI discussion
Branching strategy (Naming convention)

Jenkins is half setup, needs to implement pipeline.  
Need to accounts for everyone. (being made right now)  

Jenkins: http://35.183.21.29:8080/job/BookWyrm/1/  
default pass: changeme  

Class diagram review :  
Explicit ID   
Name of author on book   
rename name to title for review   
date on reviews and comments. (maybe on books as well)  

Included features for this sprint:  
Reviews  
Anonymous posting  
( Ratings + comments )  

user/luke/#22
branch off main, make change, pull back into main.  

git fetch  
git pull origin main  
[fix issues]  
open pull request   

user/[username]/[issue num]  

#[issue num] summary of commit  

Make contributing file with instructions on how to contribute.

---
# Week 6 Tuesday
| Date | Start | Length 
|---|---|---|
|Mar 1 2022| 6 PM CST | 30 Min

## Meeting Goals  
Check in on DB progress.  
Check that everyone knows what they can do.  
Get estimations on when people will be able to get their section done.  

DB will have progress soon  

---
# Week 6 Thursday
| Date | Start | Length 
|---|---|---|
|Mar 3 2022| 5 PM CST | 30 Min

## Meeting Goals
go over rubric
Testing
Go over github changes

testing plan in google docs
Issues for testing
Jest for front end 
testng (or jUnit)

---
# Week 7 Tuesday
| Date | Start | Length 
|---|---|---|
|Mar 8 2022| 6 PM CST | ~ Min

## Meeting Goals
Discuss features and user stories.
Ensure that everything we want to do this sprint is covered by a user story.  
Create feature issues.  
Add estimates to user stories.  

I am thinking we should plan out the dev tasks on Thursday.  

---
# Week 7 Thursday
| Date | Start | Length 
|---|---|---|
|Mar 10 2022| 5 PM CST | 30 Min

## Meeting Goals
Planning out dev tasks 

---
# Week 7 Friday
| Date | Start | Length 
|---|---|---|
|Mar 11 2022| 9 AM CST | 15 Min

More work should be done for having 5 members. 
Fully implement anonymity.
(This is what I remember him saying, feel free to add if I missed anything)

---
# Week 8 Tuesday
| Date | Start | Length 
|---|---|---|
|Mar 15 2022| 6PM CST | 5 Min

## Meeting goals
Check in and advice if needed  
Brief discussion about the seminar  

Adding a new plugin to vue usually requires a .use call to be added to the main.js file  
Proposed topics for the seminar was:  
Developing an API,  
Using someone elses API  
(I feel like other teams might find this one more useful for things like personal projects and such) 

---
# Week 8 Thurs
| Date | Start | Length 
|---|---|---|
|Mar 17 2022| 5PM CST | 10 Min

## Meeting goals
Check-in

Presi 
5pm Saturday

---
# Week 8 Thurs
| Date | Start | Length 
|---|---|---|
|Mar 17 2022| 5PM CST | 10 Min

## Meeting goals
Presentation topic 

Learning framework  
- What resources to use  
- What people find useful by types of learners.  
- What resources to use based on experience level.  
- Our experience in learning.  
- videos might be over specific.  
- Videos could be outdated.  

Our tech stack,   
- Why we chose this: picking our stack.   
  -     
- Our difficulties learning frameworks.   
  - Integrations between frameworks.    
   - 
  - Short crash course in each technology.  
   - Framework feature to talk about   
   - 



# Week 9 Tuesday
| Date | Start | Length 
|---|---|---|
|Mar 22 2022| 6PM CST | 5 Min

# goals
Check in/standup 

talked though everyone's current tasks and coordinated between people working on similar systems.

# Week 9 Thurs
| Date | Start | Length 
|---|---|---|
|Mar 24 2022| 5PM CST | 10 Min

# goals
Check in/standup 

talked though everyone's current tasks and coordinated between people working on similar systems.

# Week 10 Tuesday
| Date | Start | Length 
|---|---|---|
|Mar 29 2022| 6PM CST | 40 Min

# goals
Check in/standup 
Review rubric

talked though everyone's current tasks and coordinated between people working on similar systems.
Some demos for different in-progress/completed systems were shown.
We look to be on track for the rubric.  

# Week 10 Thursday
| Date | Start | Length 
|---|---|---|
|Mar 31 2022| 5PM CST | 20 Min

# goals
Check in/standup 

talked though everyone's current tasks.

# Week 11 Tuesday
| Date | Start | Length 
|---|---|---|
|Apr 5 2022| 6PM CST | 25 Min

# goals  
Sprint 4 prep  
Project Presentation prep (Ideally recorded by next Thursday)

For presentation, each team will give a ~13-minutes presentation to introduce their project to the class, including 2 minutes Q&A.  

Covered in the presentation:  

1) Quick recap of the project (~1 minutes)  

2) Demo of the project (~5 minutes)  

3) Discussion of the development process (6-7 minutes). You can choose a few of the following items to discuss, or something else you find interesting or relevant (avoid having overlap with your seminar presentation):  

#### Suggestions:
What was the overall architecture of your system?  
How did the project change from your initial (iteration 0) vision or stories, or did it work out as predicted?  
How is the system is tested?  
What went right in the development process?  
What went wrong in the development process?  
What would you do differently, if you had the chance to start over?  
How large is the project (number of methods, classes, etc)? How much of this is (roughly) devoted to each major system component? And any other quantifiables (e.g. if you have a record of hours spent on tasks).  
What took the most time? The least? Any surprises?  
Are there any particular design smells, or brilliant design decisions?  
Are there any outstanding bugs?  
Did any features work better than expected?  
Are you using any technologies other than what was required (e.g. JMock, GUI builders, etc.)?  
What did you learn about team or large project development? What will you start doing, keep doing, or stop doing next time?  
Can you draw any conclusions from what you've done?  
We will invite all other teams to evaluate the project.  


#### Sprint 4
Id verification
Partial search   
  Advanced search   
Add genre to book creation  
Homepage design + impl  
 top rated book of genre (Carousel)  
 newest book (Carousel)  
Image attached to books.    
- markdown/spoiler tags in textarea.    

Sec testing -> input sanitization.  
Load testing.  

# Week 11 Thurs
| Date | Start | Length 
|---|---|---|
|Apr 7 2022| 5PM CST | 5 Min

# Goals 
Standup 

Nothing to note yet.

# Week 11 Friday
| Date | Start | Length 
|---|---|---|
|Apr 8 2022| 6:45PM CST | 15 Min

Add category on search bar, so that search can be narrowed down by genre.

# Week 12 Tues
| Date | Start | Length 
|---|---|---|
|Apr 12 2022| 6PM CST | 15 Min

# Goal 
Standup

# Week 12 Thurs
| Date | Start | Length 
|---|---|---|
|Apr 14 2022| 5PM CST | 5 Min

#Goal 
Standup
