1. Sign up and login to Genius: https://genius.com/signup_or_login

2. Once logged in, head over to the API: https://genius.com/api-clients

3. Click on "New API Client" on the left sidebar (highlighted in yellow)

<p align="center">
<img width="600px" height="300px" src="https://github.com/AlexChristensen/simpleRgenius/assets/32655669/72f4fd4e-b3e3-4a11-8656-85be0f810bc8">
</p>

4. Enter in text for "APP NAME". The name doesn't matter but some text is required

5. Enter a valid website address for "APP WEBSITE URL". The website doesn't have to be real but the format needs to be proper

6. "ICON URL" and "REDIRECT URI" can be left blank

<p align="center">
<img width="600px" height="300px" src="https://github.com/AlexChristensen/simpleRgenius/assets/32655669/8a966ae1-d893-4262-8f60-aa6be459aa74">
</p>

7. Click "Save"

8. You've now set up an API client. You can get your token by clicking "Generate Your Token" (highlighted in yellow)

<p align="center">
<img width="600px" height="300px" src="https://github.com/AlexChristensen/simpleRgenius/assets/32655669/f96c9403-c8b1-4f6e-8b3d-02e40ab10b0f">
</p>

9. Copy your token

10. In R, use the following code:

```
# Store GENIUS token
Sys.setenv(
  GENIUS_API_TOKEN = "PASTE_YOUR_TOKEN_HERE"
)
```

11. Paste your token between the quotes. _Keep the quotes_

12. You should be good to go! Try it out:

```
get_lyrics(
  artist_name = "AC/DC",
  song_names = "For Those About to Rock (We Salute You)"
)
```

To keep rocking on, you'll need to generate new tokens from time to time. You can use the link output when loading {simpleRgenius} to come here and get set up again (you'll only need to generate a new token)