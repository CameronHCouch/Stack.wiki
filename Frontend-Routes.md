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


The following routes, defined in `App`, will render components.

+ `/`
  + `Splash`
  + `SessionForm` 
+ `/signin`
  + `SessionForm`
+ `/get-started`
  + `SessionForm`
  + `SearchForm`
+ `/messages/:channel_id`
  + `ChatboxSidebar`
  + `Chatbox`
+ `/messages/:channel_id/details` -- for _Channels_ & DMs
  + `ChatboxSidebar`
  + `Chatbox`
    + `Channel Details` --> dropdown buttons to show '_Channel Details_', '_Highlights_', 'Pinned Items', 'Members'
+ `/messages/:channel_id/team/:member_id` -- member profile pages
  + `ChatboxSidebar`
  + `Chatbox`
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
  + `Threads`