## Frontend Routes
Components are organized as follows:
+ `Root`
  + `App`
    + (main component)

Splash Page will have 
+ `Root`
  + `App`
    + `NavBar`
    + (main component)
    + `Footer`


The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
  + `SessionForm` 
+ `/signin`
  + `SessionForm`
+ `/get-started`
  + `SessionForm`
  + `SearchForm`
+ `/messages/:channel_id`
  + `Chatroom`
+ `/messages/:channel_id/details` -- for Channels
  + `Chatroom`
    + `Channel Details` --> dropdown buttons to show 'Details', 'Highlights', 'Pinned Items', 'Members'
+ `/messages/:channel_id/details` -- for DMs
  + `Chatroom`
    + `Conversation Details`
+ `/messages/:channel_id/team/:member_id`
  + `Chatroom`
    + `User Info` --> can click thru to `Edit Profile`

--- Bonus?
+ `/create`
  + `#confirmemail`
    + `Email Auth`
  + `#teamname`
    + `Single Input Form`
  + `#channelname`
    + `Single Input Form`
  + `#invites`
    + `Email Form`
  + `#tada`
    + `Success!`

+ `/invite/super_long_hash_string`
  + `Email Code Authorization`

+ `/threads`
  + Threads/Conversations