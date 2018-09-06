My components are organized as follows:

* `Root`
    * `Slackr App`
        * `SideBar` (i.e. NavBar)
        * main chat component

The following routes, defined in `Slackr App`, will render components to the right of the `SideBar`

* `/`
    * `Splash` - main page with link to login
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/workspaces/workspaceId/channel/channelId`
    * `chatIndex`
* `/workspaces/new`
    * `WorkspaceForm`
* `/workspaces/workspaceId/edit`
    * `WorkspaceForm`
* `/channels/new`
    * `ChannelForm`
* `/channels/channelId/edit`
    * `ChannelForm`
* `/channels/channelId`
    * `privateChatIndex`

