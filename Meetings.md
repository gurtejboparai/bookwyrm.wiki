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
| Feb 8 2022 | 6 PM CST | 55 Min

## Meeting goals:  
1. Generate user stories. (not sure how many yet)  
2. Create vision statement.  
3. Settle on a metric for performance, even if it's kinda phony.

## User Stories
### Feature List for Reference
- Anonymous book reviews  
- User roles  
- Comments (markdown in comments)  
- Book Submitting  
### Stories
#### read review
- I as a user, Would like to read reviews for a book.
#### read comment
- I as a user, Would like to read comment for a review.

#### create review
- I as a user, Would like to post a review for a book with an User ID
- I as a user, Would like to post a review for a book without a User ID
- I as a user, Would like to post a review for a book with an User ID anonymously 
- I as a user, Would like to be able to submit.
- I as a user, Would like to be able to autofill the submit form using ISBN. 

#### create comment
- I as a user, Would like to post a comment for a review with an User ID
- I as a user, Would like to post a comment for a review without a User ID
- I as a user, Would like to post a comment for a review with an User ID anonymously
- I as a user, Would like to post a review with spoiler tags.

- I as a user, Would like to post an upvote/downvote on reviews.

#### Create a rating 
- I as a user, Would like to be able to rate a book
- I as a user, Would like to be able to rate a book as a specific genre

#### Search for book
- I as a user, Would like to be able to search for book.

#### Role specific actions
- I as an author, would like to be able to set an official description for a book.
- I as an author, would like to be able to set an official genre for a book.
- I as a professional journalist, would like a tag next to my name on my reviews.
- I as a professional journalist, would like my reviews to be displayed first.

## Vision statement
### Who is it for
People who like reading - readers - book enthusiasts (to find new books)
Authors who want honest opinion  
Professional journalists who want to review guilty pleasures.  
### What is its purpose
Write reviews  
Share honest opinions 
Discover new books
Discover opinions on mainstream books
### When would someone use it (Not sure if this one is necessary)
When you want to find a new book
Author want to find out how their book is doing
Help inform purchasing decisions
When people want to share opinion
When people want to share hot takes
### Where is it available 
Online.
Desktop browser, no commitment to phones .... Yet
### Why is it a product
Give a place to find honest opinions and discover books by genre.
A place to go to write a review for a book not as a product but as a story. 
Review independently from mainstream opinions.  
### How does it serve it's purpose
By Offering an anonymous way to post opinions on books.
## Performance Metric
### API details
https://developers.google.com/books/docs/v1/using#intro  
10 requests per second

## Misc  
Future feature:
- Recommendations based on similar book reviews
- Homepage with top reviewed based on genre
- General top ratings 
https://docs.google.com/document/d/1vclCp0c5-iWobSbIVXaWmLY_4VwgUSx3tfHnuqbQrdk/edit?usp=sharing

