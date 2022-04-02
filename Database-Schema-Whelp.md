## `Users`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | firstName | string | not null, min: 3, max: 50 | 
 | lastName | string | not null, min: 3, max: 50 | 
 | email | string | not null, unique, min: 3, max: 255 | 
 | profileImageUrl | string |  | 
 | hashed_password | string | not null | 

## `Litter`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` |
 | name | string | not null, unique |
 | imageHeader | image | not null |
 | description | text | not null |
 | address | string | not null |

## `Puppy`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | litterId | integer | not null, references `Litter` | 
 | name | string | not null |
 | description | string | not null |
 | birthday | dateTime | not null |

## `Images`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | puppyId | integer | not null, references `Puppy` | 
 | image_01 | image | not null | 
 | image_02 | image | | 
 | image_03 | image | | 
 | image_04 | image | | 

## `Review`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | litterId | integer | not null, references `Litter` |
 | title | string | not null |
 | review | text | not null |

## `Favorite`
 | column name | data type | details | 
| ----------- | ----------- | ----------- |
 | id | integer | not null, primary key, increment | 
 | userId | integer | not null, references `Users` | 
 | litterId | integer | not null, references `Litter` |


![Screen Shot 2022-04-02 at 1 19 50 AM](https://user-images.githubusercontent.com/87240318/161367687-8c7e1fcc-667e-4dea-ae62-47d4cdeb3282.png)


