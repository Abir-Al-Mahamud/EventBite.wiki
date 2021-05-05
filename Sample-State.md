{
    entities {
        users: {
            5: {
                id: 5,
                email: "abc123@gmail.com",
                first_name: "Abir",
                last_name: "Mahamud",
            },

            10: {
                id: 10,
                first_name: "Joshua",
                last_name: "Menk",
            },

            2: {
                id: 2,
                first_name: "John",
                last_name: "Lion",
            },
        },

        interests: {
            4: {
                id: 4,
                genre: "Religion",
                user_id: 5,
            },
            
            15: {
                id: 15,
                genre: "Sports",
                user_id: 10,
            }

            21: {
                id: 21,
                genre: "Cooking",
                user_id: 2,
            },
        },

        events: {
            40: {
                id: 40,
                title: "The Message",
                description: "The message of all of the Prophets",
                date: "06/25/2021",
                start_time: "8:00pm",
                end_time: "9:00pm",
                category_id: 97
            },

            63: {
                id: 63,
                title: "The Revelation",
                description: "The preserved words of God",
                date: "06/31/2021",
                start_time: "7:00pm",
                end_time: "8:00pm",
                category_id: 97
            },

            18: {
                id: 18,
                title: "Lakers vs Celtics",
                description: "A classic game of basketball",
                date: "07/31/2021",
                start_time: "7:30",
                end_time: "8:30",
                category_id: 24
            },

        },

        registration: {
            33: {
                id: 33,
                buyer_id: 5,
                event_id: 40
            },

            73: {
                id: 73,
                buyer_id: 10,
                event_id: 63
            },

            13: {
                id: 13,
                buyer_id: 2,
                event_id: 18
            },
        },

        categories: {
            97: {
                id: 97,
                title: "Religion",
                description: "The purpose of existence"
            },

            24: {
                id: 24,
                title: "Sports",
                description: "A great way to stay in shape"
            },

            7: {
                id: 7,
                title: "Cooking",
                description: "Learn how to make some mean boiled white rice"
            }

            9: {
                id: 9,
                title: "Coding Showdown",
                description: "Come put your coding skills to the test"
            }

            43: {
                id: 43,
                title: "Science Compliance",
                description: "Give us your best scientific invention"
            }
        },

        bookmark_events: {
            76: {
                id: 76,
                bookmarker_id: 5,
                bookmarked_event_id: 40
            },

            86: {
                id: 86,
                bookmarker_id: 10,
                bookmarked_event_id: 63
            },

            54: {
                id: 54,
                bookmarker_id: 10,
                bookmarked_event_id: 18
            }
        }

    }

    ui: {
        loading: false,
        modal: ["sign up", "share event"]
    }

    session: {
        currentUser: 5,
        current_book_marks: 40,
        current_events_registered: 40
    }

    errors: {
        login: ["I think you might've spelled something wrong"]
        signUp: ["Your username/password was just too good, try again"]
    }
}