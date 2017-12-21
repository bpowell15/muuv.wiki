```
{
  entities: {
    workouts: {
      1:  {
        id: 1,
        title: "60th to Wall Street via Broadway",
        description: "Traffic juke",
        duration: "00:35:00",
        speed: 15.1,
        user_id: 3,
        stat_id: [4, 2, 1, 3],
        route_id: 1,
        created_at: "Fri, 10 January 2018 12:16:08"
      },
      2:  {
        id: 2,
        title: "Central Park Laps",
        description: "Snow day, burrrrrrrrrrr",
        duration: "4:13:20",
        speed: 18.3,
        user_id: 2,
        stat_id: [3, 4, 11, 2],
        route_id: 2,
        created_at: "Mon, 1 January 2017 09:39:47"
      },
      3:  {
        id: 3,
        title: "Williamsburg Bridge Jog(both ways)",
        description: "Chilly morning, good for the lungs",
        duration: "00:42:35",
        speed: 1.8,
        user_id: 25,
        stat_id: [13, 4, 11, 22, 6],
        route_id: 1,
        created_at: "Fri, 13 October 2017 14:56:12"
      }
    },
    routes: {
      1:  {
        id: 1,
        title: "Broadway Route",
        start_point: "37.708729, -122.452868",
        end_point: "37.831325, -122.523382",
        type: "ride",
        user_id: 11,
        distance: 36.7,
        elevation: 2011
      },
      2:  {
        id: 2,
        title: "Loop around the woods",
        start_point: "37.891267, -122.569239",
        end_point: "37.901708, -122.602422",
        type: "ride",
        user_id: 23,
        distance: 7.6,
        elevation: 430
      },
      3:  {
        id: 3,
        title: "Brooklyn to LES",
        start_point: "34.038200, -118.377271",
        end_point: "34.018223, -118.492871",
        type: "run"
        user_id: 25,
        distance: 8.7,
        elevation: 279
      }
    },
  users: {
    1:  {
      name: 'Joe Slow',
      height: 6.1,
      weight: 197,
      workout_ids: [3, 1, 2], 
      route_ids: [2, 4],
    },
    2:  {
      name: 'Michelle Baller',
      height: 5.4,
      weight: 115,
      workout_ids: [3, 1, 2], 
      route_ids: [3, 7],
    },
    3:  {
      name: 'Tay Swift',
      height: 5.6,
      weight: 125,
      workout_ids: [3, 1, 2], 
      route_ids: [1, 8],
    },
  }
  }
}

```