# CRC Card Template

### `ClassName`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| N/A | `N/A` |
| N/A | |
| N/A | |

# Models

### `MoodEvent`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To store mood event data: emotion, social situation, date, photo URL, etc |`User` |

### `User`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To store user data: username, date of joining, hashed password, etc | `Mood Event` |

### `Follows`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To store follower and followee for every follow | `User`|




# Model Listeners
Views implement these interfaces. The repository calls these methods appropriately.

### Interface `MoodEventListener`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Take action when a mood event is added | `MoodEvent` |
| Take action when a mood event is updated | |
| Take action when a mood event is deleted | |

### Interface `UserListener`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Take action when a user is added | `User` |
| Take action when a user is updated | |

### Interface `FollowsListener`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Take action when a follow is added | `Follows` |
| Take action when a follow is deleted | |

# Repositories

### `GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store references of listeners | |
| Add a listener | |
| Remove a listener | |

### `MoodEventRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To add a mood event to the database | `MoodEvent` |
| To remove a mood event from the database | `MoodEventListener` |
| To update a mood event in the database | |
| To get mood event data from the database | |
| Notify listeners when a mood event is added, updated, or deleted | |

### `UserRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To add a user to the database | `User` |
| To update a user in the database | `UserListener` |
| To get user data from the database | |
| Notify listeners when a user is added or updated | |

### `FollowsRepository extends GenericRepository`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To add a follow to the database | `Follows` |
| To remove a follow from the database | `FollowsListener` |

# Services

### `SessionManager`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To sign up by creating a user | `User` |
| To save login state | `UserRepository` |
| To check login state | |
| To provide logged in username | |
| To log out | |

### `AuthenticationManager`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To hash a password | `SessionManager` |
| To authenticate with the database, given a username and password | |

# Controllers
### `GenericController`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|To handle events |`GenericModel`|
| To relay appropriate information from user interface components to modify the model|`GenericView`|

### `MoodEventController`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Making, editing and deletion of mood events.|`MoodEvent`|
|Manage filtering and sorting of mood events.|`MoodEventView`|
|Sync offline-created mood events with the database||



# Views

### `GenericView`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|To update UI when notified by the model|`GenericModel`|


### `MoodEventView`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Display a list of mood events.|`MoodEvent`|
|Show the details of a chosen mood event.|`MoodEventController`
|Provide option to edit or delete a mood event|`MoodMapManager`
|Filter mood events based on criteria||
|Display a map of mood events with geolocation||

### `MoodHistoryView`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
|Display a list of mood events|`MoodEventView`|
|Allowing Filtering of mood history(By date,emotional state, etc)||

### `MainActivity`
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| To check if a participant is logged in.| `SessionManager` |
|If they are not, then navigate to login/sign up activity.||
| Otherwise, navigate to the following list activity |`FollowingListActivity`  |



