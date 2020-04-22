```javascript
{
    entities: {
        users: {
            11: {
                id: 11,
                username: "real_crazy",
                videoIds: [33,5,400],
            },
            112: {
                id: 112,
                username: "waaaaay_crazy",
                videoIds: [3,45,311],
            }
        },
        videos: {
            3: {
                title: 'Get a load of this!',
                description: 'It is truly incredible!',
                creatorId: 112
            },
            400: {
                title: 'Betcha cant play this',
                description: 'Sick guitar riffs from early 2000s youtube',
                creatorId: 11
            }
        },
        comments: {
            22: {
                body: 'Nice guitar man for real',
                authorId: 11,
                videoId: 400,
            },
            1000: {
                body: 'That was really something',
                authorId: 11,
                videoId: 3,
            }
        },
        likes: {
            14: {
                videoId: 400,
                likerId: 11,
            }
        },
        ui: {
            loading: true
        },
        errors: {
            login: ["Incorrect username/password"],
            videoForm: ["Video must have title"],
            commentForm: ["Comment must have body"],

        },
        session: {currentUserId: 1234}
    }
}

```