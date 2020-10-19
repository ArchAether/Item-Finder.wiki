# The Items Component
The Items component will handle the display of obtainable items found in the video game that is app is geared toward.

It will retrieve the data via the Items-Service, which is the component that will retrieve the data from the Database.

### item.ts
- id (For database, not in-game id. May not be exposed to the User)
- description
- category
- mapLocations
- acquisition method