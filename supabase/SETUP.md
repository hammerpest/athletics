# Setting up Supabase (Aths Opt 1.6)

About 10 minutes. Cost: $0 (free plan). Made-up data only (the 620 test students).

1. Make the project at https://supabase.com: name `ccas-athletics-staging`, region **Asia-Pacific (Sydney)**, plan Free. Save the generated database password in your password manager. Do not share it.
2. **Authentication**, then **Sign In / Providers**: turn on **Allow anonymous sign-ins**. Then **Rate Limits**: set the anonymous limit to **100**.
3. **SQL Editor**, then **+ New query**: paste all of `supabase/01-setup.sql` and press **Run**. It should say Success. It is safe to run again.
4. **Project Settings**, then **Data API**: copy the **Project URL**. Then **API Keys**: copy the **publishable** key (starts `sb_publishable_`).
5. Put both in `js/config.js` (`url` and `key`). Never use the secret or service_role key.
6. Test PINs stay while testing. Every PIN is 6 digits: Track Marshal 111111, Place Judge 222222, Recorder 333333, Time Slips 444444, Announcer 555555, Field Station 666666, Organiser 999999. Change them in the organiser's section 1 before staff use the app.

Add `?mode=local` to the address for one-device test mode with no Supabase.

## Moving to 6-digit PINs (Aths Opt 2.4)

For a project set up before Aths Opt 2.4 (4-digit PINs). Do steps 1 to 3 together, in one sitting: once the SQL has run, the old page's 4-digit keypad cannot sign in until the new page is pushed.

1. **SQL Editor**, then **+ New query**: paste all of the new `supabase/01-setup.sql` and press **Run**. It should say Success. Every job moves to its 6-digit test PIN (above). Any PIN changed before is reset to its test PIN too, because a 4-digit PIN can no longer be typed. Running it again changes nothing.
2. Push the Aths Opt 2.4 page to staging and main straight away, in the same sitting (both links use the same Supabase project, so main cannot sign in until it has the new page).
3. Sign in with 999999, open the organiser's section 1 and set new real 6-digit PINs for every job.
