# CRC Template
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

# Models

## `GenericModelRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store references to views | |
| Add a view reference | |
| Remove a view refence | |

## `MoodEvent`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `MoodEventRepository extends GenericModelRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `User`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `UserRepository extends GenericModelRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `Follows`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | N/A |
| N/A | |
| N/A | |

## `FollowsRepository extends GenericModelRepository`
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



