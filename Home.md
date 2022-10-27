# Welcome to the gossippyy wiki!

## Here is the schema information. 

### Users
| key | value |
| -- | -- |
| id | int primary |
| first_name | string |
| last_name | string |
| email | string |
| password | string |

To add:
| key | value |
| -- | -- |
| img_url | string | 
| friend_id | array of ints, foreign keys |

### Posts  
| key | value |
| -- | -- |
| id | int primary |
| content | text |
| user_id | int fk |
| timestamps | true |

Com### ments 
| key | value |
| -- | -- |
| id | int primary |
| content | text |
| post_id | int fk |
| user_id | int fk |
| timestamps | true |




