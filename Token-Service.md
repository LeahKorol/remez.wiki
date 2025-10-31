# Token Service & Automatic Refresh

This page documents the **TokenService** used for handling **JWT access and refresh tokens** in the project, including automatic refresh and request queuing.

## Overview

- Singleton service that manages **access & refresh tokens** in `localStorage`.
- Automatically refreshes tokens when expire.
- Queues requests during token refresh to avoid duplicate refresh calls.
- Redirects users to login if refresh fails.


## Key Methods

| Method | Description |
|--------|-------------|
| `getAccessToken()` | Returns the current access token from `localStorage`. |
| `getRefreshToken()` | Returns the current refresh token from `localStorage`. |
| `setTokens(access, refresh)` | Stores access and refresh tokens. |
| `clearTokens()` | Removes tokens from storage. |
| `refreshAccessToken()` | Sends a refresh request to the backend and updates tokens. |
| `handleTokenRefresh(originalRequest)` | Handles queuing of requests while token refresh is in progress. |
| `executeRequest(config, token)` | Sends HTTP request with the proper Authorization header. |


## Example Usage

```JavaScript
import { fetchWithRefresh } from './TokenService';

const response = await fetchWithRefresh('/protected-endpoint', {
  method: 'GET'
});

// Automatically refreshes the token if it has expired and retries the request

```

## Notes

- `fetchWithRefresh()` integrates with `TokenService` to simplify making authenticated requests.
- If refresh fails or no refresh token exists, the user is redirected to `/` (login page).
- Ensures secure and reliable session management throughout the frontend.
