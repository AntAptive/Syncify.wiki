# /api/config
Returns the user's configuration.

### Example response
```js
{
  "CLIENT_ID": "client_id",
  "CLIENT_SECRET": "client_secret",
  "PORT": "8888",
  "THEME": "Default",
  "VERBOSITY": "2"
}
```

# /api/getsong
Returns the current song.

### Example response
```js
{
  "playing": true,
  "stopped": false,
  "song": "Aurora (VIP)",
  "artists": [ { name: "AntAptive" } ],
  "firstArtist": "AntAptive",
  "coverArtUrl": "https://i1.sndcdn.com/artworks-B15kzRHc24eEG5kd-H6V3bA-t500x500.jpg"
}
```

# /api/setsong
Sets the current song manually, taking priority of the current song until the Spotify API returns a new song.

This endpoint can be used by developers that want to use Syncify for more than just displaying Spotify information.

POST requests to this endpoint must be in this format:
```js
{
  playing: boolean,
  stopped: boolean,
  song: string,
  artists: [
    {
      name: string
    }
  ],
  firstArtist: string,
  coverArtUrl: string,
}
```
More properties can be added anywhere within the request for any purpose, but the properties listed above are expected at the minimum.
### Example with valid format
```js
{
  "playing": true,
  "stopped": false,
  "song": "Aurora (VIP)",
  "artists": [
    {
      "name": "AntAptive"
    }
  ],
  "firstArtist": "AntAptive",
  "coverArtUrl": "https://i1.sndcdn.com/artworks-B15kzRHc24eEG5kd-H6V3bA-t500x500.jpg"
}