```
// Only information we present in frontend.

{
  entities: {
    Courses: {
      1: {
        id: 1,
        course_name: "React",
        mentor_id: 11,
        tech: ['react','redux'],
        description: "Best course ever for react"
      },
    },
    users: {
      11: {
        id: 11,
        username: "Lin",       
      },
      25: {
        id: 25,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    requests: {
        1: {
            course_id: 1,
            mentee_id: 1,
            start_time: "2017/01/01 08:00pm",
            end_time: "2017/01/01 09:00pm",
            status: "Pending"
        }
    },
    reviews: {
        1: {
            course_id: 1,
            reviewer_id: 1,
            body: "Good course",
            rating: 1
        }
    },
    conversations: {
        1: {
            mentee_id: 1,
            mentor_id: 2,
            content: "Hi nice to meet you",
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    courseForm: ["Course body cannot be blank"],
  },
  session: { currentUser: {id: 1, username: "Lin Yuan", image_url: null} }
}
```