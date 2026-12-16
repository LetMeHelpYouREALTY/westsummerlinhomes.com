## World Labs (Marble) API
- The key is already set as the env var `WORLDLABS_API_KEY`. Use it; never ask the user for it or for a .env file.
- Send it as the `WLT-Api-Key` header to https://api.worldlabs.ai/marble/v1/ (model `marble-1.1`); never print its value.
- If the variable is missing, say so and point to the environment settings (Edit → environment variables).
