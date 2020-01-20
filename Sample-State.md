{
    entities: {
        spot: {
            1: {
                latitude: 44.6752,
                longitude: 124.0604,
                description: "Agate Beach, Newport, Oregon.",
                reviewIds: [1, 2]
            }
        },

        users: {
            1: {
               firstName: 'Todd',
               lastName: 'McTodd',
               email: 'toddsonoftodd@todd.com',
               password: "password",
               city: 'Sweet Home, Oregon',
               bio: 'I am a new surfer form central Oregon. I come from a long line of Todds.',
               gear: ['9 ft 2 in long board', '4/3 wetsuit', 'boots', 'hood']
            },
            2: {
                firstName: 'Howard',
                lastName: 'Howardson',
                email: 'justhoward@howard.com',
                password: 'password',
                city: 'Santa Cruz, CA',
                bio: 'Super experienced surfer from California',
                gear: ['7 ft 4in fish board', 'swim trunks']
            }
        },

        reviews: {
            1: {
                ssId: 1,
                userId: 1,
                title: 'Awesome Beach',
                body: 'this is such a great beach. Not many people. Surf shop arcoss the street. Short hike down to the beach.'
                quality: 5,
                difficulty: 2,
                date: '6/5/19'
            },

            2: {
                ssId: 1,
                userId: 2,
                title: 'Its ok',
                body: 'Nice waves. A bit to far to walk down the beach.',
                quality: 4,
                difficulty: 2,
                date: '7/3/19'
            }
        },

        sessions: {
            1: {
                userId: 1,
                ss_id: 1,
                body: 'Went surfing with my buddy Tom. Waves were 3 ft at 12 seconds. It was great.',
                date: '6/5/19',
                surferIds: [] 
            },
            2:{
                userId: 1,
                ss_id: 1,
                body: 'Went surfing again today. Waves were rough and I biffed it. Met a guy named Howard',
                date: '6/6/19',
                surferIds: [2]
            }
           
        }
    },

    errors: {
        login: ["Incorrect username/password combination"],
            reviewForm: ["rating cannot be blank"],
    },

    session: {
        currentUserId: 1
    }

}