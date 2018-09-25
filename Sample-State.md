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
          avatarUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
        },
        25: {
          id: 25,
          username: "blue_toucan",
          avatarUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        }
      },
      channels: {
        1: {
          id: 1,
          title: "much_wow",
          description: "We do big things here at much_wow",
          messageIds: [2,3,7,6],
          memberIds: [1,2,3,4]
        },
        2: {
          id: 2,
          title: "big_things",
          description: "we have much wow here at big_things",
          messageIds: [2,3,7,6],
          memberIds: [1,2,3,4,5]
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
