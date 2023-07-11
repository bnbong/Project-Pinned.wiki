## Users

* id (Primary Key)
* user_id (UUID, Unique)
* username (VARCHAR 100)
* password (Encrypted)
* email (Unique)
* profile_image (upload to <MEDIA_ROOT>/profile_images)
* following (Foreign Key -> Follow)
* followers (Foreign Key -> Follow)
* updated_at (Timestamp)
* date_joined (Timestamp)
* last_login (Timestamp)
* is_active (Boolean)
* is_staff (Boolean)
* is_superuser (Boolean)

## Follows

* id (Primary Key)
* follower_id (Foreign Key -> Users.id)
* following_id (Foreign Key -> Users.id)
* created_at (Timestamp)

## UserDevice

* id (Primary Key)
* user (Foreign Key -> Users.id)
* fcmToken (VARCHAR 500)

## Posts

* id (Primary Key)
* user (Foreign Key -> Users.id)
* landmark (Foreign Key -> Landmarks.id)
* title
* content
* created_at (Timestamp)
* updated_at (Timestamp)

## Image

* id (Primary Key)
* post (Foreign Key -> Posts.id)
* image
* created_at (Timestamp)

## Comments

* id (Primary Key)
* user (Foreign Key -> Users.id)
* post (Foreign Key -> Posts.id)
* content
* created_at (Timestamp)
* updated_at (Timestamp)

## Likes

* id (Primary Key)
* user (Foreign Key -> Users.id)
* post (Foreign Key -> Posts.id)
* created_at (Timestamp)

## Landmarks

* id (Primary Key)
* name (Unique)
* location_lat
* location_lon
* image