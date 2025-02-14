# CRC Template
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

# Models

## `MoodEvent`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To store mood event data: emotion, social situation, date, photo URL, etc | |

## `User`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To store user data: username, date of joining, hashed password,etc | |

## `Follows`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |


# Repositories

## `GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store references to views | |
| Add a view reference | |
| Remove a view refence | |

## `MoodEventRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To add a mood event to the database | `MoodEvent` |
| To remove a mood event from the database | |
| To update a mood event in the database | |
| To get a mood event from the database | |

## `UserRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `FollowsRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

# Services

## `SessionManager`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To sign up by creating a user | `User` |
| To save login state | `UserRepository` |
| To check login state | |
| To provide logged in username | |
| To log out | |


## `AuthenticationManager`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To hash a password | SessionManager |
| To authenticate with the database, given a username and password| |

# Controllers
# Views
## `Generic View`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|To update UI when notified by the model|GenericModel|
## `MainActivity`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To check if a participant is logged in.| SessionManager |
|If they are not, then navigate to login/sign up activity.||
| Otherwise, navigate to the following list activity |FollowingListActivity  |



