**GET** `/`
- **Unauthenticated User**: Routes user to game selector splash page to choose a game map
- **Authenticated User**: Routes user to their default game map

**GET** `/account`
- **Authenticated User**: Routes user to their account settings and options

**GET** `/maps/league-of-legends`
- **All Users**: Routes user to an interactive map for league of legends

**GET** `/maps/dota-2`
- **All Users**: Routes user to an interactive map for Dota 2

**GET** `/maps/counter-strike-2`
- **All Users**: Routes user to an interactive map for counter-strike-2

**GET** `/404`
- **All Users**: Routes user to a 404 page indicating no found resource with an option to return to the previous page