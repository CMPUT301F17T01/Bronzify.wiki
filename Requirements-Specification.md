# Use Cases

|Use Case|Use Case Number|User Stories Satisfies|
|---|---|---|
|**Habits**|||
|[AddNewHabitType](#addnewhabittype)|UC 01.01.01 | US 01.01.01, US 01.02.01, and US 01.06.01|
|[ViewHabit](#viewhabit)|UC 01.02.01|US 01.03.01 and US 01.08.01|
|[EditHabit](#edithabit)|UC 01.02.02|US 01.02.01, US 01.04.01 and US 01.06.01|
|[DeleteHabit](#deletehabit)|UC 01.02.03|US 01.05.01|
|[ViewPriorityHabits](#viewpriorityhabits)|UC 01.03.01|US 01.07.01|
|**Habit Events**|||
|[LogHabitEvent](#loghabitevent)|UC 02.01.01|US 02.01.01|
|[ViewHabitEvent](#viewhabitevent)|UC 02.02.01| US 02.04.01|
|[EditHabitEvent](#edithabitevent)|UC 02.02.02| US 02.02.01, US 02.03.01, US 02.05.01, and US 02.07.01|
|[DeleteHabitEvent](#deletehabitevent)|UC 02.02.03| US 02.06.01|
|**Habit History**|||
|[HabitHistory](#habithistory)| UC 03.01.01| US 04.01.01|
|[FilteringHabitHistory](#filteringhabithistory)| UC 03.02.01| US 04.02.01 and US 04.03.01 |
|**Habit Following and Sharing**|||
|[FollowNewUserRequest](#follownewuserrequest)| UC 04.01.01| US 05.01.01|
|[RespondToFollowRequest](#respondtofollowrequest)| UC 04.02.01| US 05.02.01|
|[ViewFeedHabits](#viewfeedhabits)| UC 04.03.01| US 05.03.01|
|**Geolocation and Maps**|||
|[AttachMap](#attachmap)| UC 05.01.01| US 06.01.01 and US 06.04.01|
|[MyMapView](#mymapview)| UC 05.02.01| US 06.02.01|
|[MapViewFilter](#mapviewfilter)|UC 05.02.02| US 06.03.01|
|**Offline**|||
|[OfflineUpdate](#offlineupdate)|UC 06.01.01| US 07.01.01|
|**Others**|||
|[CreateProfile](#createprofile)|UC 07.01.01| US 03.01.01|
|[Login](#login)|UC 07.02.01| US 03.01.01|
|[ViewProfile](#viewprofile)|UC 07.03.01||
|[EditProfile](#editprofile)|UC 07.04.01||
|**Wow Factor: Leaderboards**|||
|[ViewLeaderboard](#viewLeaderboard)|UC 08.01.01| US XX.XX.XX|
|[SearchLeaderboard](#searchLeaderboard)|UC 08.02.01|US XX.XX.XX|
|[FilterLeaderboard](#filterLeaderboard)|UC 08.03.01|US XX.XX.XX|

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

[Back to Top ↑](#use-cases)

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

[Back to Top ↑](#use-cases)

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

[Back to Top ↑](#use-cases)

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

[Back to Top ↑](#use-cases)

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

[Back to Top ↑](#use-cases)

# LogHabitEvent

| Use Case Name | LogHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Log habit event in history |
| Trigger | When habit event occurs on defined date  |
| Preconditions | There must be an existing habit type and habit event |
| Postconditions | Habit event is logged in habit history |
| Basic Flow | <ol><li>Habit event occurs</li><li>User is prompted to log the habit event</li><li>User selects whether they completed the event</li><li>Habit is logged with state user chose</li></ol> |
| Exceptions | |
| Qualities | If user does not respond to prompt, considered incomplete |
| Constraints | <ul><li>Image size must be 65,536 bytes or less </li><li>Optional comment max of 20 characters</li></ul>|
| Includes | |
| Excludes | Adding habit event to habit history |
| Notes | Satisfies US 02.01.01|
| Open Issues | |

[Back to Top ↑](#use-cases)

# ViewHabitEvent

| Use Case Name | ViewHabitEvent  |
| --- | --- |
| Participating Actors | User |
| Goal | View the habit event’s comment, image, and map |
| Trigger | User selects a habit event |
| Preconditions | Viewing habit events of a habit type or the priority view|
| Postconditions | Habit event’s details are displayed |
| Basic Flow | <ol><li>User selects a habit event</li><li>System displays event information</li></ol> |
| Exceptions | |
| Qualities | |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.04.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# EditHabitEvent

| Use Case Name | EditHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Change a habit event’s details |
| Trigger | User selects the edit option |
| Preconditions | User must be viewing habit event |
| Postconditions | Habit event’s details are updated |
| Basic Flow | <ol><li>User selects create new habit event</li><li>System prompt user to enter a comment</li><li>User enters or/and confirms comment</li><li>System prompt user if they want add a image</li><ol><li>User selected yes</li><ol><li>System prompts user to take a picture or select from gallery</li><li>User selects take a new picture</li><ol><li>System opens the camera</li><li>User takes a picture</li><li>System assigns picture to habit event</li><li>Go to 5.</li></ol><li>User selects from gallery</li><ol><li>System opens the gallery</li><li>User selects a picture</li><li>System assigns picture to habit event</li><li>Go to 5.</li></ol></ol><li>User selected no</li></ol><li>System adds habit event</li></ol>  |
| Exceptions | <ul><li>3. User provides a comment longer than 20 characters</li><li>4.i.b. and 4.i.c. User provide image larger than 65,536 bytes</li></ul> |
| Qualities | |
| Constraints | <ul><li>Image size must be 65,536 bytes or less </li><li>Optional comment max of 20 characters</li><li>User owns habit event</li></ul> |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.02.01 US 02.03.01, US 02.05.01, and US 02.07.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# DeleteHabitEvent

| Use Case Name | DeleteHabitEvent |
| --- | --- |
| Participating Actors | User |
| Goal | Remove habit event from habit type |
| Trigger | User selects the delete option |
| Preconditions | User must be viewing habit event |
| Postconditions | Habit event is removed from the habit type |
| Basic Flow | <ol><li>User selects the delete option</li><li>System removes habit event from habit type</li></ol> |
| Exceptions |  |
| Qualities | |
| Constraints | User owns habit |
| Includes | |
| Excludes | |
| Notes | Satisfies US 02.06.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# HabitHistory

| Use Case name | HabitHistory |
| --- | --- |
| Participating Actors | User |
| Goal | Filter habit history |
| Trigger | User selects habit history from sidebar |
| Preconditions | User has access to sidebar |
| Postconditions | Habit history is displayed |
| Basic Flow | <ol><li>User selects selects 'view habit history'</li><li>habit history is displayed</li></ol>  |
| Exceptions |  |
| Qualities | No habits events exist, user is informed |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 04.01.01 |
| Open Issues |  |

[Back to Top ↑](#use-cases)

# FilteringHabitHistory

| Use Case name | FilterHabitHistory |
| --- | --- |
| Participating Actors | User |
| Goal | Filter habit history |
| Trigger | User types in history search bar |
| Preconditions | User is on habit history view |
| Postconditions | Habit view is filtered and updated |
| Basic Flow | <ol><li>User enters filtering text to search bar</li><li>User chooses whether to filter by types or comments</li><li>List is updated and the items are displayed</li></ol>  |
| Exceptions | No items match the search filter |
| Qualities |  |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 04.02.01 and US 04.03.01|
| Open Issues |  |

[Back to Top ↑](#use-cases)

# FollowNewUserRequest

| Use Case Name | FollowUserRequest |
| --- | --- |
| Participating Actors | User, FollowedUser |
| Goal | User follows another user based on their userID |
| Trigger | The User chooses the 'follow user' button |
| Preconditions | <ul><li>The User is not already following the FollowedUser</li><li>User can access sidebar</li><ul> |
| Postconditions | On success, the FollowedUser will now have a request from User  |
| Basic Flow |<ol><li>User selects 'follow user'</li><li>System prompts the User to enter in a ID of the user they would like to follow</li><li>The User enters a text input for the unique ID</li><li>The System will search for the user to ensure that the ID is of a valid user</li> <li>The System will send a request from the User</li></ol> |
| Exceptions | If there is no matching user |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.01.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# RespondToFollowRequest

| Use Case Name | RespondToFollowRequest |
| --- | --- |
| Participating Actors | User, RequestingUser |
| Goal | User resolves follow request |
| Trigger | The User resolves the follow request from profile |
| Preconditions | User is viewing their profile |
| Postconditions | On success, Requesting User will be following the user  |
| Basic Flow | <ol><li>User sees follow request on profile page</li><li>User resolves follow request</li> <li>Follow request is approved or denied</li><li>Follow request is removed</li></ol> |
| Exceptions | |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.02.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# ViewFeedHabits

| Use Case Name | ViewFeedHabits |
| --- | --- |
| Participating Actors | User |
| Goal | User views habits from users they are following |
| Trigger | User select 'my feed' from sidebar |
| Preconditions | User can access sidebar |
| Postconditions | User is viewing their feed  |
| Basic Flow | <ol><li>User selects 'my feed'</li><li>User views their feed</li></ol> |
| Exceptions | |
| Qualities | If no habit types exist, user is informed |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | Satisfies US 05.03.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# HabitEventMap

| Use Case name | AttachMap |
| --- | --- |
| Participating Actors | User |
| Goal | User can choose to attach map to habit event |
| Trigger |  User selects use location  |
| Preconditions | Editing Habit event|
| Postconditions | Habit even has a location |
| Basic Flow | <ol><li>User selects Map pane while editing habit event</li><li>System shows location, button to add location to even</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints | Valid Location Services |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 06.01.01 and US 06.04.01 |
| Open Issues |  |

[Back to Top ↑](#use-cases)

# MyMapView

| Use Case name | MapView |
| --- | --- |
| Participating Actors | User |
| Goal | User can view a map of nearby habit events |
| Trigger |  User selects My Map from the sidebar|
| Preconditions | Valid Location Services, Viewing the sidebar |
| Postconditions | User is viewing a map showing nearby habit events |
| Basic Flow | <ol><li>User selects My Map from the sidebar</li><li>User selects My Map from the sidebar</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes |  |
| Excludes |  |
| Notes | Satisfies US 06.02.01 |
| Open Issues |  |

[Back to Top ↑](#use-cases)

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

[Back to Top ↑](#use-cases)

# OfflineUpdate

| Use Case Name | OfflineUpdate |
| --- | --- |
| Participating Actors | User |
| Goal | User can make changes offline |
| Trigger | User goes online and local changes have been made |
| Preconditions | Changes have been stored locally |
| Postconditions | Server is updated according to local changes |
| Basic Flow | <ol><li>User makes changes</li><li>User is notified their changes will be saved locally</li></ol> |
| Exceptions |  |
| Qualities | System feels responsive and reacts quickly, Server is updated with local changes upon connection |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 07.01.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# CreateProfile

| Use Case Name | CreateProfile |
| --- | --- |
| Participating Actors | User |
| Goal | Create profile |
| Trigger | User selects new account button |
| Preconditions | Not currently logged into an account |
| Postconditions | New account created |
| Basic Flow | <ol><li>User fills out required fields</li><li>User selects create button</li></ol> |
| Exceptions | Account already exists |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 03.01.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# Login

| Use Case Name | Login |
| --- | --- |
| Participating Actors | User |
| Goal | User logs in profile |
| Trigger | User selects login button |
| Preconditions | Not currently logged into an account |
| Postconditions | User is logged in |
| Basic Flow | <ol><li>User fills in required fields</li><li>User selects login button</li></ol> |
| Exceptions | User is already logged in |
| Qualities | System feels responsive and reacts quickly |
| Constraints |  |
| Includes | |
| Excludes | |
| Notes | Satisfies US 03.01.01 |
| Open Issues | |

[Back to Top ↑](#use-cases)

# ViewProfile

| Use Case Name | ViewProfile |
| --- | --- |
| Participating Actors | User |
| Goal | Display profile details |
| Trigger | User select profile tile in sidebar|
| Preconditions | Viewing the sidebar |
| Postconditions | Display user profile |
| Basic Flow | <ol><li>User select profile tile</li><li>System displays profile page</li></ol> |
| Exceptions |  |
| Qualities | |
| Constraints | |
| Includes | |
| Excludes | |
| Notes |  |
| Open Issues | |

[Back to Top ↑](#use-cases)

# EditProfile

| Use Case Name | EditProfile |
| --- | --- |
| Participating Actors | User |
| Goal | Edit profile details |
| Trigger | Select edit button in profile |
| Preconditions | Viewing Profile  |
| Postconditions | Viewing Profile with updated information |
| Basic Flow | <ol><li>User selects edit button</li><li>System displays edit profile page</li><li>User edits desired fields</li><li>User confirms changes</li><li>User profile is updated</li></ol>  |
| Exceptions | <ul><li> User provides a comment longer than 20 characters or provides an image larger than 65,536 bytes</li></ul> |
| Qualities |  |
| Constraints |<ul><li>Image size must be 65,536 bytes or less </li><li>Optional comment max of 20 characters</li></ul> |
| Includes | |
| Excludes | |
| Notes | |
| Open Issues | |

#viewLeaderboard

| Use Case Name | viewLeaderboard|
| --- | --- |
| Participating Actors | User |
| Goal | Check the leaderboard|
| Trigger | Select leaderboard in sidebar |
| Preconditions | Viewing sidebar|
| Postconditions | Viewing Leaderboard |
| Basic Flow | <ol><li>User select leaderboard on sidebar </li><li>System displays leaderboard</li><li> User can scroll through the leaderboard, viewing the rankings</li><li></li><li>User profile is updated</li></ol>  |
| Exceptions | <ul><li> Possibly if user is offline, leaderboard data may be unavailable</li></ul> |
| Qualities |  |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | |
| Open Issues | |

# viewLeaderboard

| Use Case Name | viewLeaderboard|
| --- | --- |
| Participating Actors | User |
| Goal | Check the leaderboard|
| Trigger | Select leaderboard in sidebar |
| Preconditions | Viewing sidebar|
| Postconditions | Viewing Leaderboard |
| Basic Flow | <ol><li>User select leaderboard on sidebar </li><li>System displays leaderboard</li><li> User can scroll through the leaderboard, viewing the rankings</li><li></li><li>User profile is updated</li></ol>  |
| Exceptions | <ul><li> Possibly if user is offline, leaderboard data may be unavailable</li></ul> |
| Qualities |  |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | |
| Open Issues | |

# searchLeaderboard

| Use Case Name | searchLeaderboard|
| --- | --- |
| Participating Actors | User |
| Goal | Search the leaderboard|
| Trigger | Select leaderboard in sidebar |
| Preconditions | Viewing Leaderboard |
| Postconditions | Viewing search results  in Leaderboard |
| Basic Flow | <ol><li>User select search button</li><li>System displays edit text to enter search terms</li><li> System accepts search terms when user hits enter</li><li></li><li>Leaderboard is updated with search results</li></ol>  |
| Exceptions |  |
| Qualities |  |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | |
| Open Issues | |

# filterLeaderboard

| Use Case Name | searchLeaderboard|
| --- | --- |
| Participating Actors | User |
| Goal | Filter the leaderboard|
| Trigger | Select filter button |
| Preconditions | Viewing Leaderboard |
| Postconditions | Viewing filtered results  in Leaderboard |
| Basic Flow | <ol><li>User select filter button</li><li>Filter options, including "Time window" and "Followed users"</li><li> System accepts filter options when user hits enter</li><li></li><li>Leaderboard is updated with filtered results</li></ol>  |
| Exceptions |  |
| Qualities |  |
| Constraints | |
| Includes | |
| Excludes | |
| Notes | |
| Open Issues | |

[Back to Top ↑](#use-cases)


