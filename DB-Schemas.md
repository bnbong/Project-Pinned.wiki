## Users

* id (Primary Key)
* username (Unique)
* password (Encrypted)
* email (Unique)
* profile_picture
* updated_at (Timestamp)

## Posts

* id (Primary Key)
* user_id (Foreign Key -> Users.id)
* landmark_id (Foreign Key -> Landmarks.id)
* content
* image
* created_at (Timestamp)
* updated_at (Timestamp)

## Comments

* id (Primary Key)
* user_id (Foreign Key -> Users.id)
* post_id (Foreign Key -> Posts.id)
* content
* created_at (Timestamp)

## Landmarks

* id (Primary Key)
* name (Unique)
* location_lat
* location_lon
* image

## Likes

* id (Primary Key)
* user_id (Foreign Key -> Users.id)
* post_id (Foreign Key -> Posts.id)
* created_at (Timestamp)

## Follows

* id (Primary Key)
* follower_id (Foreign Key -> Users.id)
* following_id (Foreign Key -> Users.id)
* created_at (Timestamp)