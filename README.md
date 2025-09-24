# useGeolocation – Custom Hook

This is a custom React hook that gets the user's current location using the browser's geolocation API. It handles loading, error, and position state internally. You just call getPosition() and it updates the lat/lng values.
I also pass a callback to the hook so I can track how many times the location was requested. Useful for logging or triggering side effects.

Let me know if you want to add setup steps or turn this into a GitHub README.md.
