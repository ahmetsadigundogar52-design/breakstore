# Not a Design Request

This conversation is about **technical debugging and error handling**, not visual design or user experience guidelines.

## User's Actual Need

The user is experiencing a technical issue where:
- Their Node.js proxy application forwards requests to `api.ductify.xyz`
- When the target API goes down, Cloudflare shows a 502 Bad Gateway error
- They want their custom maintenance page to display instead

## Already Implemented

The user has already implemented:
- A Turkish maintenance page (`MAINTENANCE_PAGE` constant in routes.ts)
- Visitor logging system with IP tracking and geolocation
- Proxy routing with error handling
- Try-catch blocks that should catch API failures

## Technical Solution Needed

The user needs help with:
1. Improving error handling to catch upstream API failures
2. Ensuring the maintenance page displays when api.ductify.xyz is unreachable
3. Preventing Cloudflare 502 errors from reaching end users
4. Potentially implementing health checks and retry logic

**This is a backend/infrastructure problem, not a design problem.**

---

**No design guidelines are applicable** since the user is seeking technical implementation help for error handling and proxy configuration, not visual design or UX improvements.