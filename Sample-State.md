```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'Phil',
        email: 'iloveanime@gmail.com',
        bookmarks: [1,2,3]
      }, 
      2: {
        id: 2,
        username: 'Joe',
        email: 'jojo123@gmail.com',
        bookmarks: [2,3]
      }
    },
    animes: {
      1: {
        id: 1,
        title: 'Black Clover',
        synopsis: "Black Clover is set in a world where people who inhabit it have magical powers. A young man named Asta is born without any magic power, but against all odds, he was given a grimoire. Now that young man is on his journey to become the Wizard King.",
        genreIds: [2]
      },
      2: {
        id: 2,
        title: 'One Piece',
        synopsis: "Gol D Roger was the most powerful man alive. When he was excecuted, he let the world know that he buried everything he has in one place, known as One Piece. Pirates from all around the world set sail looking for the treasure that will turn the world upside down. Luffy, a young man, starts his journey to become the pirate king and obtain the greatest treasure in the world, the One Piece.",
        genreIds: [2, 3]
      },
      3: {
        id: 3,
        title: 'Dragon Ball Z',
        synopsis: "Goku is a young man obsessed with fighting the strongest around. Goku and his friends aim to test their skills at the renowned, World Tournament. What they didn't know was how they would be fighting to keep the world from being destroyed.",
        genresIds: [2]
      }
    },
    episodes: {
      1: {
        id: 1,
        title: 'Episode 1",
        anime_id: 1,
        video_link: https://www.youtube.com/embed/lXCWb-hkJp4
      }
    },
    genres: {
      1: {
        id: 1,
        category: 'Mystery'
      },
      2: {
        id: 2,
        category: 'Action'
      },
      3: {
        id: 3,
        category: 'Adventure'
      },
      4: {
        id: 4,
        category: 'Romance'
      },
      5: {
        id: 5,
        category: 'Horror'
      }
    },
  ui: {
    loading: true/false,
    darkmode: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    search: ['Show searched does not exist, please check spelling'],
    list: ['Selected show is already on your list']
  },
  session: {
    currentUserId: 2
  }
}
```