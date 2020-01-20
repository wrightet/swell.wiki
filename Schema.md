# User
| Users    | Data Type | Constraints |
| ---------| :---------:| -----------:|
|`id`| integer| required, index, primary_key|
|`first_name`| string | required |
|`last_name` | string | required |
|`email` | string |required, indexed|
|`password_digest` | string | required|
|`city` | string | optional|
|`gear` | array | optional|
|`bio`  | string | optional|

# Surf Spots (SS)

|Spots| Data Type | Contraints|
| --------|:-------:|---------:|
|`id`| integer| required, index, primary_key|
|`latitude`| float | required |
|`longitude`| float| required|
|`description`| text| optional|

# Favorites
|Favorites| Data Type | Contraints|
| --------|:-------:|---------:|
|`userId`| integer| required, indexed, foreign_key|
|`ss_id` | integer| required, indexed, foreign_key|

# Reviews
|Reviews| Data Type| Constraints|
| --------|:-------:|---------:|
|`id`| integer| required, index, primary_key|
|`title` | string | optional|
|`date`| date | required|
|`body`| text| optional|
|`quality`| integer| required, inclusion: 1..5|
|`difficulty`| integer | required, inclusion: 1..5|
|`ss_id`| integer | required, indexed, foreign_key|
|`user_id`| integer| required, indexed, foreign_key|

# Surf Sessions
|Session| Data Type| Constraints|
| --------|:-------:|---------:|
|`id`| integer| required, index, primary_key|
|`user_id`| integer| required, indexed, foreign_key|
|`ss_id` | integer | required, indexed, foreign_key|
|`body` | text | required|
|`date`| date | required|