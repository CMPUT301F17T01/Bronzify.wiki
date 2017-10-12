# Use Cases
##### _Note: Not final_

|Use Case|Use Case Number|User Stories Satisfies|
|---|---|----|
|[AddNewHabitType](#addnewhabittype)|UC 01.01.01 | US 01.01.01, US 01.02.01, and US 01.06.01|
|[ViewHabit](#viewhabit)|UC 01.02.01|US 01.03.01 and US 01.08.01|
|[EditHabit](#edithabit)|UC 01.02.02|US 01.02.01, US 01.04.01 and US 01.06.01|
|[DeleteHabit](#deletehabit)|UC 01.02.03|US 01.05.01|
|[ViewPriorityHabits](#viewpriorityhabits)|UC 01.03.01|US 01.07.01|
|[LogHabitEvent](#loghabitevent)|UC 02.01.01|US 02.01.01, US 02.02.01, and US 02.03.01|
|[ViewHabitEvent](#viewhabitevent)|UC 02.02.01| US 02.04.01|
|[EditHabitEvent](#edithabitevent)|UC 02.02.02| US 02.05.01|
|[DeleteHabitEvent](#deletehabitevent)|UC 02.02.03| US 02.06.01|
|[HabitHistory](#habithistory)| UC 03.01.01| US 04.01.01|
|[FilteringHabitHistory](#filteringhabithistory)| UC 03.02.01| US 04.02.01 |
|[FilteringHabitHistoryComment](#filterhistorycomment)| UC 03.02.02| US 04.03.01 |
|[FollowNewUserRequest](#follownewuserrequest)| UC 04.01.01| US 05.01.01|
|[AcceptNewUserRequest](#acceptnewuserrequest)| UC 04.02.01| US 05.02.01|
|[ViewFriendsHabits](#viewfriendshabits)| UC 04.03.01| US 05.03.01|
|[AttachMap](#attachmap)| UC 05.01.01| US 06.01.01 and US 06.04.01|
|[MapView](#mapview)| UC 05.02.01| US 06.02.01|
|[MapViewFilter](#mapviewfilter)|UC 05.02.02| US 06.03.01|
|[OfflineUpdate](#offlineupdate)|UC 06.01.01| US 07.01.01|

# AddNewHabitType

| Use Case Name | AddNewHabitType |
| --- | --- |
| Participating Actors | User |
| Goal | Create a new habit type |
| Trigger | User selects create new habit |
| Preconditions | On main activity |
| Postconditions | New habit type is created |
| Basic Flow | <ol><li>New Habit button is selected</li><li>New Habit activity is displayed</li><li>User enters desired values</li><li>User confirms selections</li><li>New habit type is created</li></ol> |
| Exceptions | <ul><li>Chosen values must be appropriate</li><li>User can cancel the process</li></ul> |
| Qualities | System feels responsive and reacts quickly |
| Constraints | <ul><li>Habit titles can be no more than 20 characters long</li><li>Habit reason can be no more than 30 characters</li></ul> |
| Includes | |
| Excludes | |
| Notes | Satisfies US 01.01.01, US 01.02.01 and US 01.06.01 |
| Open Issues | |

# ViewHabit

| Use Case Name | ViewHabit |
| --- | --- |
| Participating Actors | User, Habit Owner (User could be habit owner) |
| Goal | View habit information |
| Trigger | User selects existing habit |
| Preconditions | Viewing list of habits |
| Postconditions |  |
| Basic Flow | <ol><li>Habit is selected</li><li>Habit information is displayed</li></ol> |
| Exceptions | <ul><li>Habit must exist</li><li>User can exit the view</li></ul> |
| Qualities | <ul><li>System feels responsive and reacts quickly</li><li>Habits should have a plan for what days of the week it should occur</li><li>A graph displays a ratio of completed to uncompleted</li></ul> |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 01.03.01 and US 01.08.01 |
| Open Issues | |


# EditHabit

| Use Case Name | EditHabit |
| --- | --- |
| Participating Actors | User |
| Goal | Edits values of a chosen habit |
| Trigger | User chooses value to edit on the view screen |
| Preconditions | Viewing a habit |
| Postconditions | Editable values are changed |
| Basic Flow | <ol><li>Quantity is selected</li><li>New value is entered</li><li>User confirms changes</li><li>Habit values are changed</li></ol> |
| Exceptions | <ul><li>Chosen values must be appropriate</li><li>User can cancel the process</li></ul> |
| Qualities | <ul><li>System feels responsive and reacts quickly</li><li>Habits should have a plan for what days of the week it should occur</li></ul> |
| Constraints | <ul><li>Habit titles can be no more than 20 characters long</li><li>Habit reason can be no more than 30 characters</li><li>The habit viewed belongs to the user</li></ul> |
| Includes | |
| Excludes | |
| Notes | Satisfies US 01.02.01, US 01.04.01 and US 01.06.01 |
| Open Issues | |

# DeleteHabit

| Use Case Name | DeleteHabit |
| --- | --- |
| Participating Actors | User |
| Goal | Deletes chosen habit |
| Trigger | User selects ‘Delete Habit’ from view screen |
| Preconditions | Viewing a habit |
| Postconditions | Habit is deleted |
| Basic Flow | <ol><li>Deletion button is pressed</li><li>User confirms deletion</li><li>Habit is deleted</li></ol> |
| Exceptions | <ul><li>Habit must exist</li><li>User can cancel the process</li></ul> |
| Qualities | System feels responsive and reacts quickly |
| Constraints | The habit must belong to the user |
| Includes | |
| Excludes | |
| Notes | Satisfies US 01.05.01 |
| Open Issues | |

# ViewPriorityHabits

| Use Case Name | ViewPriorityHabits |
| --- | --- |
| Participating Actors | User |
| Goal | Display list of habit events happening today |
| Trigger | User select ‘Priority Habits’ from sidebar |
| Preconditions | On main activity, sidebar is open |
| Postconditions | View of habits only displays priority habits |
| Basic Flow | <ol><li>Sidebar is opened</li><li>’Priority Habit’ button is selected</li><li>Activity displays priority habits</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints | <ul><li>If no priority habits exist, a message notifies user on the empty view</li></ul> |
| Includes | |
| Excludes | |
| Notes | Satisfies US 01.07.01 |
| Open Issues | |

# LogHabitEvent

| Use Case Name | LogHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Log habit event in history |
| Trigger | When habit event occurs on defined date  |
| Preconditions | There must be an existing habit type and habit event |
| Postconditions | Habit event is logged in habit history |
| Basic Flow | <ol><li>Habit event occurs</li><li>User is prompted to log the habit event</li><li>User selects whether they completed the event</li><li>Habit is logged with state user chose</li></ol> |
| Exceptions | <ul><li> User provides a comment longer than 20 characters</li><li> User provide image larger than 65,536 bytes</li></ul> |
| Qualities | If user does not respond to prompt, considered incomplete |
| Constraints | <ul><li>Image size must be 65,536 bytes or less </li><li>Optional comment max of 20 characters</li></ul>|
| Includes | |
| Excludes | Adding habit event to habit history |
| Notes | Satisfies US 02.01.01, US 02.02.01, and US 02.03.01|
| Open Issues | |

# ViewHabitEvent

| Use Case Name | ViewHabitEvent  |
| --- | --- |
| Participating Actors | User |
| Goal | View the habit event’s comment, image, and map |
| Trigger | User selects a habit event |
| Preconditions | Habit event must exist |
| Postconditions | Habit event’s details are displayed |
| Basic Flow | <ol><li>User selects a habit event</li><li>System displays all information</li></ol> |
| Exceptions | |
| Qualities | |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.04.01 |
| Open Issues | |

# EditHabitEvent

| Use Case Name | EditHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Change a habit event’s details |
| Trigger | User selects the edit option |
| Preconditions | Habit event must exist |
| Postconditions | Habit event’s details are updated |
| Basic Flow | <ol><li>User selects create new habit event</li><li>System prompt user to enter a comment</li><li>User enters or/and confirms comment</li><li>System prompt user if they want add a image</li><ol><li>User selected yes</li><ol><li>System prompts user to take a picture or select from gallery</li><li>User selects take a new picture</li><ol><li>System opens the camera</li><li>User takes a picture</li><li>System assigns picture to habit event</li><li>Go to 5.</li></ol><li>User selects from gallery</li><ol><li>System opens the gallery</li><li>User selects a picture</li><li>System assigns picture to habit event</li><li>Go to 5.</li></ol></ol><li>User selected no</li></ol><li>System adds habit event</li></ol>  |
| Qualities | |
| Constraints | <ul><li>Image size must be 65,536 bytes or less </li><li>Optional comment max of 20 characters</li></ul> |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.05.01 |
| Open Issues | |

# DeleteHabitEvent

| Use Case Name | DeleteHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Remove habit event from habit type |
| Trigger | User selects the delete option |
| Preconditions | Habit event must exist |
| Postconditions | Habit event is removed from the habit type |
| Basic Flow | <ol><li>User selects the delete option</li><li>System removes habit event from habit type</li></ol> |
| Exceptions |  |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.06.01 |
| Open Issues | |

# HabitHistory

| Use Case name | HabitHistory |
| --- | --- |
| Participating Actors | User |
| Goal | Filter habit history |
| Trigger | User selects habit history |
| Preconditions | User is on habit view |
| Postconditions | Habit view is filtered and updated |
| Basic Flow | User selects Habit view tab  |
| Exceptions | No habits created |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 04.01.01 |
| Open Issues |  |

# FilteringHabitHistory

| Use Case name | FilterHabitHistory |
| --- | --- |
| Participating Actors | User |
| Goal | Filter habit history |
| Trigger | User selects filter |
| Preconditions | User is on habit view |
| Postconditions | Habit view is filtered and updated |
| Basic Flow | <ol><li>User enters filtering text to search bar</li><li>List is updated and the items are displayed</li></ol>  |
| Exceptions | No items match the search filter |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 04.02.01 |
| Open Issues |  |

# FilteringHabitHistoryComment

| Use Case name | FilterHabitHistoryComment |
| --- | --- |
| Participating Actors | User |
| Goal | Filter habit history comments |
| Trigger | User selects filter |
| Preconditions | User is on habit view |
| Postconditions | Habit view is filtered and updated |
| Basic Flow | <ol><li>User enters filtering text to search bar</li><li>List is updated and the items are displayed</li></ol>  |
| Exceptions | No items match the search filter |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 04.03.01 |
| Open Issues |  |

# FollowNewUserRequest

| Use Case Name | FollowUserRequest |
| --- | --- |
| Participating Actors | User, FollowedUser |
| Goal | User follows another user based on their userID |
| Trigger | The User chooses the 'add friend' button |
| Preconditions | The User is not already following the FollowedUser |
| Postconditions | On success, the FollowedUser will now have a request from User  |
| Basic Flow |<ol><li>System prompts the User to enter in a ID of the user they would like to follow</li><li>The User enters a text input for the unique ID</li><li>The System will search for the user to ensure that the ID is of a valid user</li> <li>The System will send a request from the User</li></ol> |
| Exceptions | If there is no matching user |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.01.01 |
| Open Issues | |

# AcceptNewUserRequest

| Use Case Name | AcceptNewUserRequest |
| --- | --- |
| Participating Actors | User, RequestFromUser |
| Goal | User accepts another user based on their userID |
| Trigger | The User accepts the friend request |
| Preconditions | The User is not already following the FollowedUser |
| Postconditions | On success, the FollowedUser will now have a request from User  |
| Basic Flow | <ol><li>System prompts the User to enter in a ID of the user they would like to follow</li><li>The User enters a text input for the unique ID</li><li>The System will search for the user to ensure that the ID is of a valid user</li> <li>The System will send a request from the User</li></ol> |
| Exceptions |If there is no matching user, if the user declines |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.02.01 |
| Open Issues | |

# ViewFriendsHabits

| Use Case Name | ViewFriendsHabits |
| --- | --- |
| Participating Actors | User, RequestFromUser |
| Goal | User can view friends following feed |
| Trigger | The User selects button |
| Preconditions | The User is not already following the FollowedUser |
| Postconditions | On success, the FollowedUser will now have a request from User  |
| Basic Flow | <ol><li>System prompts the User to enter in a ID of the user they would like to follow</li><li>The User enters a text input for the unique ID</li><li>The System will search for the user to ensure that the ID is of a valid user</li> <li>The System will send a request from the User</li></ol> |
| Exceptions |If there is no matching user |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.03.01 |
| Open Issues | |

# AttachMap

| Use Case name | AttachMap |
| --- | --- |
| Participating Actors | User |
| Goal | User can choose to attach map to habit |
| Trigger |  User chooses map  |
| Preconditions | Habit Event must exist, Valid Location Services |
| Postconditions |  |
| Basic Flow | <ol><li>User selects Feed tab under Friends view</li><li>System displays all recent habit events of Friends currently following</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 06.01.01 and US 06.04.01 |
| Open Issues |  |

# MapView

| Use Case name | MapView |
| --- | --- |
| Participating Actors | User |
| Goal | User can view a map of habit filtered habit events |
| Trigger |  User selects map |
| Preconditions | Habit Event must exist, Valid Location Services |
| Postconditions |  |
| Basic Flow | <ol><li>User filters habit event history</li><li>System displays filtered habit history</li><li>User clicks on map tab</li><li>System displays a map with all locations of filtered habit events</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 06.02.01 |
| Open Issues |  |

# MapViewFilter

| Use Case name | MapView |
| --- | --- |
| Participating Actors | User |
| Goal | User can view a map of habit filtered habit events |
| Trigger |  User selects map |
| Preconditions | Habit Event must exist, Valid Location Services |
| Postconditions |  |
| Basic Flow | <ol><li>User selects Map tab under Friends view</li><li>System displays map with all recent habit events of Friends</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 06.03.01 |
| Open Issues |  |


# OfflineUpdate

| Use Case Name | OfflineUpdate |
| --- | --- |
| Participating Actors | User |
| Goal | If user has made changes while offline, local changes are sent to the server when connectivity is regained |
| Trigger | User goes online and local changes have been made |
| Preconditions | Changes have been stored locally |
| Postconditions | Server is updated according to local changes |
| Basic Flow | <ol><li>User makes changes while offline</li><li>User comes online</li><li>Server is updated according to local changes</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly, user is notified that updates have been applied |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 07.01.01 |
| Open Issues | |





