```javascript

{ 
  entities: {
    users: {
      1: {
        id: 1, 
        username: "TimC1229",
        name: "Timothy Chang",
        likedSongs: [15], 
        likedPlaylists: [6, 7],
        likedAlbums: [9],
      },
      2: {
        id: 2, 
        username: "TheGoat6",
        name: "Michael Jordan",
        likedSongs: [15, 16], 
        likedPlaylists: [7],
        likedAlbums: [9, 20],
      }
    },
    songs: {
      15: {
        id: 15, 
        title: "As It Was",
        artist_id: 12,
        album_id: 9
      },
      16: {
        id: 16, 
        title: "Superhero",
        artist_id: 16,
        album_id: 20
      }
    },
    playlists: {
      6: {
        id: 6, 
        title: "Happy Songs",
        author_id: 1,
        public: true,
        songs: [15],
        playlist_photo_url: (...)
      },
      7: {
        id: 7, 
        title: "Hype Songs",
        author_id: 2,
        public: false,
        songs: [16],
        playlist_photo_url: (...)
      }
    },
    artists: {
      12: {
        id: 12, 
        name: "Harry Styles",
        Description: "I was part of One Direction",
        albums: [9]
      },
      16: {
        id: 16, 
        name: "Metro Boomin",
        Description: "I make rap music",
        albums: [20]
      }
    },
    albums: {
      9: {
        id: 9, 
        title: "Harry's House",
        artist_id: 12,
        published_date: "05/20/2022",
        songs: [15],
        album_photo_url: (...)
      },
      20: {
        id: 20, 
        title: "Heroes and Villains",
        artist_id: 16,
        published_date: "12/02/2022",
        songs: [16],
        album_photo_url: (...)
      }
    } 
  },
  ui: {
    loading: true/false,
    listening: true/false
  },
  errors: {
    login: ["Username or Password was incorrect, please try again"],
    searchBar: ["The entity you searched could not be found, please try again"],
  },
  session: { currentUserId: 1 }
  } 

}