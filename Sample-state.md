```````js

{
    entities: {
        books: {
            1: {
                id: 1,
                title: "The Book of Love",
                author: "Lenore Kandel",
                year: "1966",
                description: "Collection of love poems by the Beat poet Lenore Kandel,
                              they were banned for decades due to their explicit sexual nature.
                              The Love Book’s obscenity trial became the longest-running in San Francisco’s 
                              history. The book was considered lost until 2003.",
                imgUrl: 'https://somerandomspaceholder1.com',
                readStatus: 'read',
                reviewIds: [1, 4, 20],
            },
            2: {
                id: 2,
                title: "Dharma Bums",
                author: "Jack Kerouac",
                year: "1958",
                description: "Semi-fictional novel occurring after the events of On the Road. 
                            It's a book about the seek of spiritual transcendence in experiences 
                            in the outdoors, cities and parties. It features the legendary 1955 
                            Six Gallery reading where the poet Allen Ginsberg read 'Howl' for the 
                            first time.",                                   
                imgUrl: 'https://somerandomspaceholder2.com'
                readStatus: 'to read',
                reviewIds: [12, 44, 2],
            },
            3: {
                id: 1,
                title: "Howl and other poems",
                author: "Allen Ginsberg",
                year: "1956",
                description: "Collection of poems by the Beat poet Allen Ginsberg. Contains the 
                              author's most famous poem 'Howl', the poem gained attention due to 
                              the obscenity trial that followed its publication.",
                imgUrl: 'https://somerandomspaceholder3.com'
                readStatus: 'currently reading',
                reviewIds: [2, 3, 5],
            }
        }

        users: {
            11: { 
                id: 11,
                username: GregoryCorso,
                bookshelfIds: [ 1, 5, 9]
            },
            22: {
                id: 22,
                username: DianeDiPrima,
                bookshelfIds: [5, 8]
             },
            33: {
                id: 33,
                username: GarySnyder,
                bookshelfIds: [2, 3, 4]
             }
        },

        bookshelves: {
            1: { 
                id: 1,
                name: "poetry",
                bookIds: [1, 2, 4, 6],
                userId: 1
            },
            2: { 
                id: 2,
                name: "Beat Generation"
                bookIds: [3, 9],
                userId: 3
            },
            3: { 
                id: 3,
                name: "novel"
                bookIds: [5, 7],
                userId: 5
            },
        },

       reviews: {
          1: { 
                id: 1,
                userId: 1,
                bookId: 3,
                body: "A poetry book worth reading if you like counterculture from the 60's."
                rating: 5,
            },
           2: { 
                id: 2,
                userId: 2,
                bookId: 2,
                body: "I enjoyed reading this book, it has a very interesting insight on the way we tend to think 
                      about spirituality, meditation and zen."
                rating: 5,
            },
            3: { 
                id: 3,
                userId: 3,
                bookId: 1,
                body: "I was surprised about the way Kandel expresses her desire from a female perspective and its 
                       enjoyment in a simple but strong language."
                rating: 5,
            }
       }
    }

    ui: {

    },

    errors: {
        login: ["Incorrect user /password"],
        bookform: ["Book title cannot be blank"]
    },

    session: {
        currentUserId: 5
    }
}