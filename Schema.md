# Schema

## Users

| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| username |    string   |   not null, unique, indexed|
| email | string |  not null, unique, indexed   |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |


##  Posts
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, unique |
| author_id | integer | not null, indexed, foreign key |
| body | string | null |

## Answers
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| post_id |    integer   |   not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| body | string | null |

## Upvotes
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| post_id |    integer   |   not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

* Unique combination of user_id and post_id

## Downvotes
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| post_id |    integer   |   not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

* Unique combination of user_id and post_id