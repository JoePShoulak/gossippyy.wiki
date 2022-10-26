Welcome to the gossippyy wiki!


```
Users
-- | --
ID | int primary
First Name | string
Last Name | string
Email | string
Hashed password | string
img url | string
FriendIDs | array of ints, foreign keys



Posts |  
-- | --
ID | int primary
User Id | Int foreign key
body | string
date posted | date
  

Comments |  
ID | int primary
User Id | Int foreign key
Post ID | int foreign key
body | string
date posted | date


```





