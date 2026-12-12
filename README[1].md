# Office Tracker (React)

## Put it online (once)
1. Create a project at supabase.com.
2. SQL Editor > New query > paste all of `supabase-setup.sql` > Run.
3. Authentication settings: turn OFF "Allow new users to sign up".
4. Open `index.html` (the built one) in a text editor and replace PASTE_SUPABASE_URL and
   PASTE_PUBLISHABLE_KEY (publishable/anon key only, never the secret key).
5. Upload that `index.html` to a web host with https (for example Netlify Drop).
6. Open the web address on any device and log in as `admin`.

Never upload `supabase-setup.sql` to the website or GitHub: it contains the password and passphrase.

## Change the code
    npm install
    npm run dev       # local preview
    npm run build     # writes the single file dist/index.html

The source was recovered from the earlier built file, so some variable names inside functions are short.
