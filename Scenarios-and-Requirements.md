## The Scenario
Merve is a research assistant at Galatasaray University. She needs to preapeare some materails for lesssons which she teachs, and she needs to do some research for her thesis at the same time. Moreover, she likes search new recipes and cooking them. The other passion of her is travelling. She spents almost the all summer holiday at different places. She is doing all the explatories different sites. For example, she usually find good articles at the different websites by using google scholar. On the other hand, she finds out good recipies sometimes while surfing the internet, youtube, instagram etc. She keeps liked ones by taking screenshots or saving urls to the notepad. However, she complains that she cannot find related urls or photographs together and cannot organize them. Also, she sometimes forgets why save the screenshot because she cannot add a note on them. She remarks that it would be greate if there is a application to enable to organize the urls and screenshots, make a comment, label the informations and be able to keep private if it is required.

## The Application Terminology
* Post: Post is the smallest part which contains subject and willing to share substance and created date. Moreover, it can include labels, comments, links.
* Label: label means that keywords. Each post can contain more than 1 label.
* Subject: subject is the main topic of the post. One post can have only one subject.
* User: User is who has an account on the system.
* Link: Link enables to associate related topics.
* Homepage: Followed topics are listed at the homepage.

## Requirements

### Functional Requirements
1. The system shall work on all of the web browsers.
2. The system shall enable to label a post.
3. The system shall enable to create a new label.
4. The system shall enable to use existing labels.
5. The system shall enable to create a new post.
6. The system shall enable to edit the existing post.
7. The system shall enable to add more than one label to the post.
8. The system shall enable to add posts to the main subject.
9. The system shall enable to log out. 
10. The system shall enable to sign up with name, surname, and e-mail adress.
11. The system shall enable to create and verify the password at sign up stage.
12. The system shall enable to required fields which are name, surname, e-mail address, password and security question and answer.
13. The system shall have to profile page which user can add occupation, interests etc.
14. The system shall enable to delete post and label by user who add the post.
15. The system shall provide displaying the user informations and editing them.
16. The system shall provide editing on shared contents.
17. The system shall enable to group informations which are in the same subject.
18. The system shall enable to link the same kind of the topics when it is willed.
19. The system shall enable to show popular subjects.
20. The system shall enable to comment not only user’s own posts but also the other users’s posts.
21. The system shall enable to direct change password page, when user clicks forgot password field.
22. The system shall enable to enter and control correctness of the e-mail address, security question and answer, while user is changing the password.
23. The system shall show error message when e-mail, security question or answer is not correct in the change password page.
24. The system shall display the subjects and posts created and modified dates, labels, links, and author of the subject in home page.
25. When user clicks to follow button on the subject, the system shall enable following the willed content.
26. The system shall enable to add data as text, photograph, audio, pdf, and video.
27. When user chose public option for the subject, the system shall show the subject’s content everyone.
28. When user chose private option for the subject, the system shall hide the subject’s content from the other users.
29. If a user does not fill mandatory fields on sign up process, then the system shall show detailed error message to the user.
30. If a user does not enter username, email or password correctly, then the system shall display error message.
31. The system shall display posts which are followed by the user in home page by ordering the post created date descending.
32. The system shall enable to unfollow the users which are currently following.

### Non-Functional Requirements
1. The system shall be written in python with Django.
2. The system shall keep passwords by encoding in the database. 
3. The system shall be able to upload each pages less than 1 sec.
