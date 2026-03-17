### Functional Requirements

* A Progress Bar: 
> A audio progress bar to show the current audio playing progress.

> Showing the total length of audio at the end of the progress bar.

> Showing the start/current time of audio at the beginning of the progress bar.

> Allows user to slide the progress bar.

* Smart State Sync: 
> A backend that save “time-to-second” data for the playing audio when user clicks stop or switch the audio.

> Use an API to fetch the audio progress saved in the backend when user return to the audio.

* Instant Content Switching: 
> A button for playing Music.

> A button for playing Podcast.

* Volume Toggle: 
> An animation that allows user to change volume when long click and swipe to right and left.

* Information board:
> Audio type (Music/Podcast).

> Audio's name.

> Author.

> Audio's cover.

> Description (Optional).

* Loading Audio:
> Download the entire audio into current cache before start playing.

> Check the current cache including the audio or not before downloading.

* Playlist UI:
> Display the list of audios.

> Highlight the current playing audio.

* Sign-in UI:
> Placeholder for email.

> Send OTP button.

> Placeholder for OTP.

> Signin/Submit button.

* Sign-up UI:
> Placeholder for first name.

> Placeholder for last name.

> Placeholder for date of birth.

> Placeholder for email.

> Signup/Submit button.

* Register new user backend:
> Save user sign up info to the database.

> Check if the user exist using email.

> If exist redirect to sign in page.

> If the user is new, send activation link to the user via email.

> Only activate user account after user click on the activation link.

* User Profile UI:
> Display user's name.

> Display date of birth.

> A button allows user to link to Spotify/Apple Music/Youtube Music.

* User Profile Backend:
> Fetch user's profile.

> Use API to link user account with Spotify/Apple Music/Youtube Music.


### Non-functional Requirements
> Button should be clickable.

> Clear audio cache.

> Audio info should be display clearly.

> Database encryption.

> Show loading icon/message/pop-up if audio is not ready.

> Show message if the existing user trying to register.

> Display error messages when input types are wrong or wrong email address.