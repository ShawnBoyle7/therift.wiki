# Users:

**POST** `/api/users`

> Creates a new user when they sign up

**GET** `/api/users/:userId`

> Retrieves a user's information by ID

**PUT** `/api/users/:userId`

> Updates a user's information by ID

**DELETE** `/api/users/:userId`

> Deletes a user's account

**POST** `/api/auth/login`

> Logs the user in and returns an authentication token

**POST** `/api/auth/logout`

> Logs out the authenticated user

**POST** `/api/auth/forgot-password`

> Allows an unauthenticated user to send a password reset email with a secure token

**POST** `/api/auth/reset-password`

> Allows the user to reset their password after clicking the reset option


# Scenarios

**POST** `/api/scenarios`

> Creates a new scenario assigned to the associated user

**PUT** `/api/scenarios/:scenarioId`

> Updates a scenario when changes are made to the interactive map associated with the scenario

**GET** `/api/scenarios`

> Retrieves all scenarios for the authenticated user

**GET** `/api/scenarios/:scenarioId`

> Retrieves a specific scenario by ID

**GET** `/api/scenarios?search=keyword&sort=date`

> Retrieves scenarios matching the search criteria

**POST** `/api/scenarios/folders`

> Creates a new folder

**PUT** `/api/scenarios/:scenarioId/move-to-folder/:folderId`

> Moves a scenario into a specific folder

**DELETE** `/api/scenarios/:scenarioId`

> Deletes the selected scenario from the user's scenarios