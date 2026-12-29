# Game App Frontend Progress

Frontend for a team trivia game. It includes the player site and an admin panel in one app, and talks to the `game-app-backend` API.

**Stack:** Next.js, TypeScript, shadcn/ui, Tailwind CSS, TanStack Query, React Hook Form, Zod, next-intl

**Reference sites:** [Seen Jeem](https://seenjeemkw.com/), [Mkhmkh](https://mkhmkh.com/), [Golbha](https://golbha.com/)

## How to use this file

- Work through the phases in order, one task at a time.
- Mark a task `[x]` when it is done.
- Record decisions and open questions in the notes at the bottom.

## Status

- **Current phase:** 1. Setup
- **Next task:** Clean up the starter project

## 1. Setup

- [ ] Clean up the starter project
  - [ ] Upgrade Next.js to the latest patch release
  - [ ] Replace Material UI with shadcn/ui and Tailwind CSS
  - [ ] Remove the starter assets and placeholder page
  - [ ] Run the frontend on port 3001 and update the backend `CORS_ORIGINS` and `FRONTEND_URL`
- [ ] Create the theme with brand colors, fonts for Arabic and English, and light and dark modes
- [ ] Add shared UI components, dialogs, toasts, loading states, and error states
- [ ] Set up languages
  - [ ] Keep next-intl with Arabic and English and RTL support
  - [ ] Load available languages from `GET /languages`
  - [ ] Merge frontend strings from `GET /languages/:code/messages`
  - [ ] Send the current language with every API request
- [ ] Add the API client
  - [ ] Typed requests with TanStack Query
  - [ ] Handle the backend error format and stable error codes
  - [ ] Refresh the access token automatically
- [ ] Add authentication
  - [ ] Sign up and log in
  - [ ] Google and Apple sign-in
  - [ ] Email verification and password reset
  - [ ] Log out
  - [ ] Protect private routes
- [ ] Create the public, player, and admin layouts
- [ ] Add account settings for profile and language

## 2. Core game

- [ ] Landing page
- [ ] Category catalog grouped by section, with search and filters
- [ ] Game setup
  - [ ] Choose a game mode
  - [ ] Pick categories
  - [ ] Name the teams and select lifelines
  - [ ] Handle running out of credits
- [ ] Classic game board
  - [ ] Category columns and point cells
  - [ ] Team score panels and current turn
  - [ ] Question screen with image, audio, and video
  - [ ] Reveal the answer and award points
  - [ ] Use lifelines
  - [ ] Score adjustments, undo, finish, and abandon
  - [ ] Report a question
- [ ] Results screen
- [ ] Game history with resume

## 3. Content admin

- [ ] Admin sidebar and role-based access for admins, moderators, and question editors
- [ ] Sections
- [ ] Categories
- [ ] Questions
- [ ] Media library with uploads
- [ ] Review workflow for submitting, approving, rejecting, and unpublishing
- [ ] Question import from CSV or Excel with a validation preview
- [ ] Question reports

## 4. Payments

- [ ] Store with packages and currency selection
- [ ] Checkout with discount codes and gift purchases
- [ ] Order status and order history
- [ ] Credit balance and credit history
- [ ] Gift codes and redemption
- [ ] Billing admin
  - [ ] Packages and prices
  - [ ] Gift codes
  - [ ] Discount codes

## 5. Extra game features

- [ ] Hex game board
- [ ] Custom categories
  - [ ] Create and edit private categories and questions
  - [ ] Upload custom media
  - [ ] Submit for review or withdraw
  - [ ] Play private categories in a game
- [ ] Live rooms
  - [ ] Host opens a room and shares the join code
  - [ ] Players join with or without an account and choose a team
  - [ ] Live game view on players' phones
  - [ ] Buzz in and use team lifelines
  - [ ] Host manages players and the buzzer
- [ ] Tournaments
  - [ ] Create and run private tournaments
  - [ ] Browse and register for public tournaments
  - [ ] Bracket view and starting matches

## 6. Admin extras

- [ ] Dashboard with overview, trends, content, and revenue stats
- [ ] Users, roles, and credit adjustments
- [ ] Languages and message overrides
- [ ] Translation editor for sections, categories, questions, packages, and tournaments
- [ ] Public tournament management and match host assignment

## 7. Launch readiness

- [ ] Responsive layouts for TV, laptop, and phone
- [ ] Accessibility and keyboard navigation
- [ ] Page titles, metadata, and SEO
- [ ] Tests for the main flows
- [ ] Production build and deployment

## Decisions

- The player site and admin panel live in one Next.js app. The admin panel is under `/admin`.
- shadcn/ui and Tailwind CSS are used for both areas.
- The refresh token is stored in an httpOnly cookie through Next.js route handlers.
- The backend remains the source of truth for permissions. The frontend only hides what a role cannot use.
- The host's game board is designed for a TV or laptop, and the live-room player view is designed for phones.
- TanStack Table is used for admin tables, Recharts for charts, Motion for animations, and socket.io-client for live rooms.

## Open questions

- What is the game's name, logo, and brand colors?
- Should Arabic or English be the default language?
- Where will the frontend be deployed?
