* `Root`
    * `App`
         * `sideNavBar`
         * `main nav bar`
         * (main components go here)

The following routes, defined in `App`, will render components after both the `sideNavBar` and `main nav bar`

* `/` (not logged in)
    * `Splash`
* `/` (logged in)
    * `Side nav-bar`
        * contains all the user's servers
    * `Content`
        * contains recent news and patch notes
* `/login`
    * SessionForm
* `/SignUp`
    * SessionForm
* `/servers/:serverId` (not private)
    * `Side nav-bar`
        * contains all the user's servers
    * `Content`
        * automatically directs to 'general' channel
        * contains list of channels
        * contains chat logs of 'general' channel
* `/servers/:serverId` (private)
    * `Side nav-bar`
        * contains all the user's servers
    * `Content`
        * contains chat logs of the channel
*`/servers/:serverId/channels/:channelId
    * `Side nav-bar`
        * contains all the user's servers
    * `Content`
        * contains list of channels
        * contains chat logs of current channel