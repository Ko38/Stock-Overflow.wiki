# Schema

## users

| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| username |    string   |   not null, unique, indexed|
| email | string |  not null, unique, indexed   |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
##  questions
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| title |    string   |   not null, unique |
| author_id | integer | not null, indexed, foreign key |
| body | string | null |

* author_id references users
* index on author_id

## answers
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| question_id |    integer   |   not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| body | string | null |

* index on question_id, author_id
* author_id references users
* question_id references questions

## upvotes
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| question_id |    integer   |   not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

* question_id references questions
* author_id references users
* Unique combination of user_id and question_id

## downvotes
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|------:|
| id |  integer | not null, primary key |
| question_id |    integer   |   not null, indexed, foreign key |
| user_id | integer | not null, indexed, foreign key |

* question_id references questions
* author_id references users
* Unique combination of user_id and question_id