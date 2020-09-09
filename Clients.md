This library utilizes different clients to pull different data from the API.
Keep in mind that some client's API calls are more costly then others

This library provides the following clients
- GameClient -> Gets data about a given game like Player stats or Team data such as dragons, barons, etc...
- LeagueClient -> Gets data about a league like lcs, lpl, or lck. the most useful field is the league ID which is used in the other clients
- ScheduleClient -> Gets the start and end dates for a given split along with the list of matches for that split
- TeamClient -> Gets data about the teams and the players on them
- TournamentClient -> Gets the overall stats about a split such as a teams wins and losses
- RawEsportsApiHttpClient -> Allows you to put your own query against the esports api
- EsportsApiHttpClient -> This is an extendable client that holds and HTTP client you can use to build more clients