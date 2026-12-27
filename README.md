# ATF Todo

A multi-user to-do list web app with accounts, multiple named lists, and server-side storage.

**Live app:** https://endwell88.github.io/Atf-project/

## Features
- Sign up, log in, log out, and persistent sessions
- Create, rename, and delete multiple named lists
- Add, edit, delete, and complete/uncomplete items
- Open-item counter for the selected list
- Each account only sees its own lists and items

## Stack
- Frontend: HTML, CSS, and vanilla JavaScript in index.html
- Backend: Supabase (managed authentication and Postgres database)
- Database tables: lists (id, user_id, name) and items (id, user_id, list_id, title, completed)
- Security: Supabase Auth hashes passwords; Row Level Security policies restrict rows to their owner (user_id = auth.uid()). Only the public anon key is used in the frontend.
- Hosting: GitHub Pages over HTTPS

## Local setup
1. Clone this repository.
2. Create a free Supabase project.
3. Create the lists and items tables above and enable Row Level Security with owner-only policies.
4. Put your Supabase project URL and anon key in index.html where createClient is called.
5. Serve the folder, for example: python3 -m http.server 8000
6. Open http://localhost:8000 and sign up with an email and password.

## Known issues
- Email confirmation may be required by Supabase Auth settings before first login.
- The UI is intentionally minimal for the warmup exercise.
## Test Account
Email: test@atf.local
Password: atf1234
