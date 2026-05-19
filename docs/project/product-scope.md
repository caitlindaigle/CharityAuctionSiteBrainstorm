## Product goals & non-goals

I am creating a web application that will be used to help a popular live streamer manage the logistics associated with an annual charity fundraising event stream.

## Product scope

### What this application will do

- Allow users to browse a gallery of charity auction listings
- Allow users to view individual charity auction listing pages
- Allow users to create and modify their accounts and log in to the auction system
- Allow admin users to create/modify auction listings and view user information
- Implement lightweight lifecycle management via:
    - Auction listing state: `DRAFT`, `PUBLISHED`, `ARCHIVED`, `DELETED`
    - Auction event state: `SCHEDULED`, `OPEN`, `CLOSED`, `DONATION_CONFIRMED`, `FULFILLED`, `CANCELLED`

### What this application will not do

- Manage money (all donations will be handled by the Extra Life system directly)
- Integrate with the YouTube livestream directly (out of scope)
