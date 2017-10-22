# Database Shcmea

### users
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| email | string | not null, unique |
| password_digets | string | not null |
| session_token | string | not null |

### authors
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| name | string | not null, unique |
| image_url | string | not null, unique |

### recipes
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| author_id | integer | foreign key (authors) not null, unique |
| yield | string | not null |
| time_minutes | int | not null |
| description | string | not null |
| featured | boolean | not null, default: false |
| image_url | string | not null, unique |

### comments
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| user_id | integer | foreign key (users), not null |
| recipe_id | integer | foreign key (recipes), not null | 
| parent_id | integer | foreign key (comments) |
| body | string | not null |

### comment_likes
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| user_id | integer | foreign key (users), not null |
| comment_id | integer | foreign key (comments), not null |

### ingredients
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| content | string | not null |
| order | integer | not null |

### steps
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| content | string | not null |
| order | integer | not null |

### recipe_saves
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| user_id | integer | foreign key (recipes), not null |

### recipe_ratings
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| user_id | integer | foreign key (recipes), not null |
| rating | integer | not null, between 1-5|

### recipes_marked_cooked
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| user_id | integer | foreign key (recipes), not null |

### tags
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| content | string | not null, unique | 

### recipe_tags
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| tag_id | integer | foreign key (tags), not null |

### collections
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| title | string | not null, unique |
| description | string | not null |

### collection_recipes
| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | primary key, not null, unique |
| recipe_id | integer | foreign key (recipes), not null |
| collection_id | integer | foreign key (collections), not null |

 



















