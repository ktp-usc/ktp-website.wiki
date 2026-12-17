This Wiki is primarily meant for internal documentation purposes, so that the next Product Manager can read through this document and pick off where the last Product Manager left off.

**If you're another Kappa Theta Pi chapter looking to implement an application portal/online voting system, please contact us via soktp@mailbox.sc.edu!** We'd be happy to set up a quick call and provide you with more resources than this Wiki.

*Last updated: December 2026 (after Fall 2026 Recruitment). The previous version, written after Spring 2026 Recruitment, is in this page's history.*

## Overall Structure

The website has two main parts:

* **Public site** (`app/(site)`): landing page, Members, Rush, Our Work (`/clients`), Donate, and Calendar (`/calendar`, members only).
* **Member Portal** (`app/portal`): what you see depends on your account type (`APPLICANT`, `PNM`, `BROTHER`, `CHAIR`, `LEADERSHIP`, `ALUMNI`).
  * **Applicants:** home page, application(s), bid letter, settings.
  * **Pledges:** pledge home page, pledge points (check in to events with a code).
  * **Actives:** active points, voting, rushee endorsements, Career Center (company reviews and resources), calendar.
  * **Exec/Leadership:** application viewer, events (create events, view attendance), point requirements, member progress, voting sessions, modify roster, and setting the current semester (on the Leadership page).

Which account types can open which portal pages is decided in `lib/auth/portalPaths.ts`, `lib/auth/roles.ts` and `proxy.ts`. API routes check permissions themselves with the helpers in `lib/auth/guards.ts`.

## Backend Implementation

* **Stack:** Next.js 16 (App Router), React 19, Tailwind, shadcn/ui components (`components/ui`), TanStack Query for data fetching.
* **Database:** Neon (Postgres) through Prisma 7. The schema is in `prisma/schema.prisma`. It stores accounts, applications, comments, events, attendance, point requirements, votes, career reviews and the current semester.
* **Auth:** Neon Auth (`lib/auth`).
* **File storage:** Vercel Blob, for headshots and resumes.
* **Neon branches:** a GitHub Action (`.github/workflows/neon-track-branch.yml`) creates a Neon database branch for every Git branch and deletes it when the branch is deleted.
* **Migrations:** never edit a migration that has already been committed. Change `schema.prisma` and create a new migration instead.

For our API routing best practices, please refer to the following document: [Neon Standard KTP Website](https://docs.google.com/document/d/1oYeqAo4Gk4EOuQzgJ3KVOhxUPXj58uGe1F98iO7moRk/edit?usp=sharing)

If you don't have access, please contact the current Director of Technical Development or Infrastructure Chair.

### Running it locally

```
npm install        # also runs prisma generate
npm run dev
npm run lint
```

There is no automated test suite yet. You'll need a `.env` file. Ask the Director of Technical Development or Infrastructure Chair for the values, and never commit them.

* **Required:** `DATABASE_URL` (use your own Neon branch, never production) and `NEON_AUTH_BASE_URL`.
* **Optional:**
  * `NEXT_PUBLIC_ENABLE_PUBLIC_SIGN_UP=1` opens the sign-up page. It must be `1`, not `true`.
  * `BLOB_READ_WRITE_TOKEN` is only needed to test headshot and resume uploads. Get it from the Vercel dashboard (the project's Storage tab, then the Blob store), or run `vercel env pull` after `vercel link`. Both need access to the Vercel team. It's safer to create a separate Blob store for development so test uploads don't mix with real headshots and resumes.
  * `VOTE_SALT` is set in production. It isn't needed locally.

## Every Recruitment Cycle Checklist

Do these before each rush cycle opens:

* **Set the current semester** on the portal's Leadership page (for example `SPRING 2027`). New applications are tagged with this semester, and the exec application viewer only shows applications from the current semester. If no semester is set, new applications get tagged `ERROR`.
* **Update `/rush`** (`app/(site)/rush/page.tsx`): the semester name, the event schedule (dates, times, locations) and the Google Calendar dates in the subtitle.
* **Update the application deadline link.** The "This application is due..." Google Calendar link is hardcoded in `app/portal/(content)/application/[id]/page.tsx`.
* **Update the bid letter** at `public/bid-letter.pdf`.
* **Check the application limit.** `MAX_APPLICATIONS_PER_USER` in `lib/applications.ts` is currently **3**, but the Constitution says rushees may rush KTP at most **twice**. Confirm which is right before the next cycle.
* **Add new photos** to the landing page and `/rush`.
* **Pledge coffee chats:** `npm run create-coffee-chats` creates one coffee chat event per brother/chair/leadership account. It only previews by default. See the comment at the top of `scripts/create-coffee-chat-events.ts` for options, including `--apply` to write to the database.

## Done Since Spring 2026

For context, these items from the previous version of this Wiki have been finished:

* Applications are tagged by semester, and old applications no longer show in the exec viewer.
* Applicants who were denied can apply again, up to the application limit.
* An application is created automatically when an account is created.
* When an application is first submitted, its major, minor, resume, headshot and phone number are copied to the account. Grad year and classification are not copied, and edits made after the first submit don't reach the account.
* `/members` is generated from brother accounts instead of being hardcoded.
* Pledges have their own account status and portal pages.
* Pledge and active points tracker, with events and check-in codes managed by exec.
* Calendar page (Google Calendar embed with a subscribe link).
* The exec voting page now refreshes automatically, and results update automatically.
* Unused duplicate header and footer components were deleted.

## Known Bugs and Open Fixes

* **Voting:** the exec side refreshes automatically, but the brother voting page (`/portal/voting`) only refreshes when you come back to the tab, so brothers can still see a stale question. Cutoffs and a final list of bids/waitlist are still not built.
* **Status updates are visible immediately:** when exec changes an application status, the applicant sees it right away (even at 2 AM). It could be "delayed" until the status email goes out in the morning.
* **No autosave on applications:** the Spring 2026 survey's most common complaint was losing essay text. There is still no autosave.
* **Dark mode resets on refresh:** `components/ThemeToggle.tsx` doesn't save the setting anywhere.
* **Application created without a semester:** if an applicant somehow has no application and saves one, the fallback in `app/api/applications/me/route.ts` creates it without a semester, so it gets the schema default `SPRING 2026` and won't show in the exec viewer. This is rare, because one is now created at sign-up, but the fallback should use the current semester.
* **Exec viewer:** could look the same as the applicant's view, with comments on the right and the resume on the left.
* **Hardcoded SVGs:** a lot of the line art in the portal is still hand-written `<svg>` code. Replace it with icons from `lucide-react`, which is already installed.
* **Applicant event attendance:** rush event attendance on applications is still added by exec. Members already check in with a code. A QR code that holds that code would make check-in easier for both.

## Cleanup Needed

The file structure needs work before it gets any worse:

* **Dead duplicate pages:** `app/portal/exec/applicants/` and `app/portal/applicant/` appear to be old copies that nothing links to (the applicant viewer even redirects to `/applicant/applications`, which isn't a real route). Confirm they're unused, then delete them.
* **Exec viewer is outside the portal:** the exec application viewer that is actually used lives at `app/exec/applications/[id]`, outside `/portal`, so the portal's route protection in `proxy.ts` doesn't cover it. The data is still protected because its API routes check permissions, but it should move under `app/portal`.
* **Two hooks folders:** hooks are split between `hooks/` and `client/hooks/`, and both `hooks/use-mobile.ts` and `hooks/use-mobile.tsx` exist. Pick one folder.
* **Leftover files:** `_to_delete/`, `data.sql` and `update_prisma_checksum.sql` in the repo root, `data/members.ts` (no longer needed now that `/members` uses accounts) and the old casino-theme images (`public/Images/cards.png` and `chips.png`).
* **API code:** a lot of the API code was AI-generated near the end of the first sprint and is repetitive. There are also overlapping helper files, like `lib/applications.ts` next to `lib/applications/` and `lib/events.ts` next to `lib/events/`.

## Potential Features for the Next Sprint

* **Automated Emails:** send a pre-written email whenever an application's status changes (for example, Under Review → Interview: "Hi [Name], congrats, you got an interview!"), ideally with a branded HTML header. This might cost money depending on the email provider.

* **Employer Login / Resume Bank:** let employers enter a code and see every brother's resume (every account already has a resume PDF). There is an `employers` table in the schema, but nothing uses it yet.

* **Alumni Features:** the `ALUMNI` account type exists, but alumni get nothing special. Ideas: an alumni database instead of a spreadsheet, letting alumni update their contact info, and invitations to Alumni Weekend.

* **Event RSVP:** the calendar exists, but there's no way to RSVP. Could take the burden off GroupMe/Discord.

* **Paying Dues:** a link for brothers and pledges to pay dues through Stripe or a similar service, maybe with an email reminder if they haven't paid. (The `/donate` page is for outside donations, not dues.)

* **Expanding /clients (Our Work):** with more projects every semester, the page could have sub-pages per project or semester, show symposiums, and show upcoming clients during rush.

* **Landing Page Design:** the public pages look good, but we can go much further: 3D or animated elements, more photos. The more impressive the site looks, the better.

* **Look at the KTP Indiana Portal:** they have a lot of features, some of which we might want.

  * Website: [Indiana Website Documentation](https://www.ktpiu.com/docs) and go to "Website Technology Stack"
  * Repo: [Indiana Website + Portal GitHub](https://github.com/Aadvait-Hirde/KTP-Indiana/)

## Spring 2026 Feedback Survey (Summary)

After Beta Class Spring 2026 Recruitment (70 accounts created), we surveyed applicants who accepted bids and current Actives. The portal was generally rated easy to use and visually appealing. Most of the complaints have since been fixed. These are still open and are listed in the bugs section above: losing application text (no autosave), dark mode resetting on refresh, and the voting page needing reloads.

Good luck!
