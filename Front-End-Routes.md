My components are organized as follows:

* `Root`
    * `Slackr App`
        * `SideBar` (ie. NavBar)
        * main chat component

The following routes, definied in `Slackr App`, will render components to the right of the `SideBar`

* `/`
    * `Splash` - main page with link to login
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/workspaceId/channelId`
    * `chatIndex`
* `/channelId`
    * `privateChatIndex`
