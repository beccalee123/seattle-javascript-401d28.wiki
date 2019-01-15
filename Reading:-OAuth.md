## OAuth Roles
- Third-party application: "client"
  - the application attempting to access the user's account. Needs user persmission
- API: "resource server"
  - API server used to access the user's info
- Authorization server:
  - Presents the interface where the user approves or denies request. Could be the same as the API server in smaller-scale projects
- The user: "resource owner"
  - The person giving access to some portion of their account

## Authorization
Must get authorization from user. Several grant types available:
- Authorization code: for apps running on a web server, browser-based, and mobile apps
- Password for logging in
- Client credentials for application access
- Implicit (used to be recommended for clients without a secret)

## Web Server Process
- Create a log-in link
- User sees authorization prompt
- User clicks allow and is redirected back to site with an auth code
- Compare state
- Token exchange > server exchanges auth code for an access token
- Server replies with access token and expiration time or error

## Single-Page Apps Process
- Same as above, but no secret is used

## Mobile Apps Process
- Similar to web server and single-page apps, but with a couple of extra considerations
- Ideally, server will support PKCE, which can help verify safely on native apps
- For web browsers, you can launch a mobile browser for authentication, but NEVER use a web view in your native app