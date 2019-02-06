# Request chain explanation, step by step. 

### 1. User input for location generates a list of shows
  - Songkick API returns list of shows from query
### 2. From the shows, these are then parsed for artist name
 - Back end sorts out the artist names from the list of shows
### 3. Artist names are then cross referenced against Spotify API to try and find songs
 - List of artists will need to be queried one at a time from Spotify to find their artist ID's
 - The artist ID's will then need to be listed, and queried against Spotify Top Tracks API
 - Grab top track from each artist and return it with a playable link to listen to songs for upcoming shows in your area.

## External Credits: 
* flatMap help found on stack overflow by [Bunyamin Coskuner](https://stackoverflow.com/questions/44698649/angular-2-combine-three-http-calls-with-flatmap-rxjs)