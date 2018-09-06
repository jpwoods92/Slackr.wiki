```
{
    entities: {
      messages: {
        1: {
          id: 1,
          body: "bluebirds like blueberries",
          userId: 11,
          parentMessageId: 11,
          channelId: 1
        },
        2: {
          id: 2,
          body: "bluebirds also like blue potatoes",
          userId: 25,
          parentMessageId: null,
          channelId: 2
        },
        3: {
          id: 3,
          body: "bluebirds are more like fruit",
          userId: 11,
          parentMessageId: 25,
          channelId: 2
        }
      },
      users: {
        11: {
          id: 11,
          username: "blue_macaw",
          messageIds: [1, 3],
          replyIds: [1],
          avatarUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
        },
        25: {
          id: 25,
          username: "blue_toucan",
          messageIds: [2],
          replyIds: [1, 3],
          avatarUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        }
      }
      channels: {
        1: {
          id: 1,
          title: "much_wow",
          workspaceId: 1,
          description: "We do big things here at much_wow",
          memberIds: [1,2,3,4]
        },
        2: {
          id: 2,
          title: "big_things",
          workspaceId: 2,
          description: "we have much wow here at big_things",
          memberIds: [1,2,3,4,5]
        }
      }
      workspaces: {
        1: {
          id: 1,
          title: "super_planet_pals",
          url: 'super-planet-pals.slackr.com',
          channelIds: [1,5,4,3],
          description: "We do big things here at much_wow",
          memberIds: [1,2,3,4]
        },
        2: {
          id: 2,
          title: "big_awesome",
          url: 'big-awesome.slackr.com',
          channelIds: [2,1,5,3],
          description: "we have much wow here at big_things",
          memberIds: [1,2,3,4,5]
        }
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      messageForm: ["Message body cannot be blank"],
    },
    session: { currentUserId: 2 }
  }
```
