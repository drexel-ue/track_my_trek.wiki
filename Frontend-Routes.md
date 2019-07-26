#### Frontend Routes

The organizational structure for components is as follows:

* `Root`
  * `App`
    * `Nav Bar`
    * (Main content to be injected here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/signup`
  * `SessionForm`
* `/login`
  * `SessionForm`
* `/my_home/dashboard`
  * `Dashboard`
* `/my_home/activity_feed`
  * `ActivityFeed`
* `/my_home/qs_dashboard`
  * `QsDashboard`
* `/treks`
  * `TrekIndex`
    * `TrekIndexItem`
* `/treks/find`
  * `RouteFindForm`
* `/routes/create`
  * `RouteCreateForm`
* `/workouts`
  * `WorkoutsIndex`
* `/workouts/create`
  * `WorkoutCreateForm`
* `/workouts/import`
  * `WorkoutImportForm`
* `/goals`
  * `GoalsIndex`
* `/goals/create`
  * `GoalForm`
* `/friends`
  * `FriendsIndex`
* `/friends/find`
  * `FriendFindForm`
* `/friends/invite`
  * `FriendInviteOptions`
* `/profile/:userId`
  * `UserIndex`
* `/account/settings`
  * `EmailPasswordUpdateForm`
* `/account/my_profile`
  * `ProfileUpdateForm`
* `/account/contact`
  * `EmailSettingsForm`
* `/account/display_settings`
  * `DisplaySettingsForm`
* `/account/privacy`
  * `PrivacySettingsForm`
* `/account/connect`
  * `ConnectedAccountsForm`
* `/devices`
  * `DevicesIndex`