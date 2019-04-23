# Project Description
## 1.Problem Statement
Now, online opinion has great influence on people when they are making the decision whether to watch a movie. However, there’re lots of fake online reviews provided by movie promoters to misguide us and we can hardly realize that before watching the movie. Therefore, a website with real opinions is needed to help solve the problem.

## 2.Proposed Solution
Movie Review is not only an online reviewing application, but also a platform for movie lovers to share their opinions about movies. Social interaction is implemented in our website that people can follow others and like others’ reviews. 
We do not connection with the movie provider. And our expected profit is from advertisement and subscription. Thus, we can guarantee all the rate and reviews shown in our website must be real. No fake information is allowed. 
There is one 3rd party API used in our web application: The Movie Database (TMDb) API. This API is used to help provide movie information for our website. As we can just get all extra information like casts directly from TMDb, we do not have to store these data in our database, which saves a lot of space. Moreover, it supports users to search for movies. 

## 3.Potential Users
Our website is designed for users who like movies and would like to share their feelings with others after watching a movie. People in the community can add movies to their favorite list, rate the movie and write reviews to show their opinion.

## 4.Web Service
Our project uses a public web service: The movie database(TMDb), which is a popular, user editable database for movies, to implement the search and details pages. For example, in the home page, we will send a request to get now-playing movies and then display them

## 5.Domain Object
Our project contains three domain objects: User, Movie, Review.

-User: User model contains all necessary information about users. The user’s role is defined in ‘type’. There are 3 types of user: Admin, Unpaid User (User), Paid User (VIP). All their social network in the community will be recorded with the help of ‘reviews’, ‘favorite’, ‘likedReview’, ‘follower’, ‘following’.       
               
-Movie: A movie will be added to the database from TMDb only after people visited its details page. All information like movie’s title, release date, poster file path, overview, the TMDb id, are included in the model. Besides, reviews by users are also contained.

-Review: Review model contains title, description, rate, reviewer and his/her username, ‘db_id’ for reference in TMDb, number of likes, poster path.

## 6.User role
We have implemented 3 roles in our project: Admin, Unpaid User (User), Paid User (VIP).

Admin: Admin is the administrator of the website. They have the highest authority. They can view all paid and unpaid users in management page. Though they can delete any reviews, they can only delete unpaid users.

Unpaid User (User): Unpaid Users are the main target users of our application. They have almost all accessibility. They can write reviews, search movies, follow others, be followed by others, add movie to their favorite list etc. But they must watch the advertisement when they log in or they want to search something.

Paid User (VIP): Paid User are just like unpaid user. But they do not have to watch the ads and they cannot be deleted by administrator.

