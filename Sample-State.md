
{

    entities: {

        users: {
            5: {
                id: 5,
                username: 'Secular Yalk',
                createdVideoIds: [5, 25, 32, 80],
                likedVideoIds: [23, 32]
            },
            22: {
                id: 22,
                username: 'Poodle Puppet Pals',
                createdVideoIds: [1, 2, 12, 60],
                likedVideoIds: [21, 55]
            }
      },

        videos: {
            30: {
                id: 30,
                title: 'Does it Rhyme with Orange',
                description: 'Spoiler! It does not!',
                views: 1000,
                commentIds: [13, 39],
                likeCount: 129,
                dislikeCount: 100
            },
            34: {
                id: 34,
                title: 'New Hot Dance',
                description: 'Two cool for toc tik',
                views: 4,
                commentIds: [21, 18, 54],
                likeCount: 2,
                dislikeCount: 1
            }
      },

      comments: {
            30: {
                id: 30,
                body: 'Clearly, this needs much more cowbell',
                authorId: 5,
                likeCount: 22,
                dislikeCount: 50,
                createdAt: 12:15 pm
            },
            34: {
                id: 34,
                body: '30 seconds of my life I will never get back now. Thanks - I hate it',
                commentIds: [21, 18, 54],
                likeCount: 4,
                dislikeCount: 113,
                createdAt: 12:15 am
            }
      },

      ui: {
      },

      errors: {
            login: ["Try one of your other three passwords"],
            uploadFail: ["Something went wrong in the ether - Please upload again"],
            commentFail: ["Once in a lifetime chance to think before you speak - Comment did not post."],
      },

      session: {
            currentUserId: 23
      },

 }
