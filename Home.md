Welcome to the gossippyy wiki!


```
Users
-- | --
id | int primary
first_name | string
last_name | string
email | string
password | string

*/ img_url | string
friend_id | array of ints, foreign keys
*/


Posts  
-- | --
id | int primary
content | text
user_id | int fk

timestamps: true
// created_at
// updated_at


Comments 
-- | --  
id | int primary
content | text
post_id | int fk
user_id | int fk

timestamps: true
// created_at
// updated_at

```





