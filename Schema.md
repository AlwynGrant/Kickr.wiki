## Database tables & data relationship breakdown

![](https://raw.githubusercontent.com/AlwynGrant/Kickr/main/imagesW/Kickr%20Schema.png)

## Users
| Column | Data | Constraints |
| :---: | :---: | :---: |
| id | Integer | Primary Key, Not Null | 
| username | Varchar(50) | Not Null, Unique | 
| email | Varchar(100) | Not Null, Unique | 
| hashedPassword | Varchar | Not Null | 
| createdAt | Timestamp | | 
| updatedAt | Timestamp | | 

## Comments
| Column | Data | Constraints |
| :---: | :---: | :---: |
| id | Integer | Primary Key, Not Null | 
| userId | Integer | Foreign Key, Not Null | 
| imageId | Integer | Foreign Key, Not Null | 
| comment | Text | Not Null | 
| createdAt | Timestamp |  | 
| updatedAt | Timestamp |  | 

## Albums
| Column | Data | Constraints |
| :---: | :---: | :---: |
| id | Integer | Primary Key, Not Null | 
| userId | Integer | Foreign Key, Not Null | 
| title | Varchar(255) | Not Null | 
| createdAt | Timestamp |  | 
| updatedAt | Timestamp |  | 

## Images
| Column | Data | Constraints |
| :---: | :---: | :---: |
| id | Integer | Primary Key, Not Null | 
| userId | Integer | Foreign Key, Not Null | 
| albumId | Integer | Foreign Key, Not Null | 
| imageUrl | Varchar | Not Null | 
| description | Text | | 
| createdAt | Timestamp |  | 
| updatedAt | Timestamp |  | 
