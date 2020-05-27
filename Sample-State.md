
{

    entities: {

        users: {
            5: {
                id: 5,
                username: 'Secular Yalk',
                createdVideoIds: [5, 25, 32, 80],
                authoredCommentIds: [23, 32]
            },
            22: {
                id: 22,
                username: 'Poodle Puppet Pals',
                createdVideoIds: [1, 2, 12, 60],
                authoredCommentIds: [21, 55]
            }
      },

        videos: {
            30: {
                id: 30,
                title: 'Does it Rhyme with Orange',
                views: 1000,
                commentIds: [13, 39],
                likeIds: [32, 100]
            },
            34: {
                id: 34,
                title: 'New Hot Dance',
                views: 4,
                commentIds: [21, 18, 54],
                likeIds: [18, 36]
            }
      },

      comments: {
            30: {
                id: 30,
                body: 'Clearly, this needs much more cowbell',
                authorId: 5,
                likeIds: [12],
                createdAt: 12:15 pm
            },
            34: {
                id: 34,
                body: '30 seconds of my life I will never get back now. Thanks - I hate it',
                commentIds: [21, 18, 54],
                likeIds: [18, 36],
                createdAt: 12:15 am
            }
      },

      likes: {
            2: {
                id: 2,
                likerId: 22,
                likeableType: 'video',
                likeableId: 5,
            },
            42: {
                id: 42,
                likerId: 80,
                likeableType: 'comment',
                likeableId: 88,
            },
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
