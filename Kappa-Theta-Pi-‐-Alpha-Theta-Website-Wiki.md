This Wiki is primarily meant for internal documentation purposes, so that the next Product Manager can read through this document and pick off where the last Product Manager left off.

**If you're another Kappa Theta Pi chapter looking to implement an application portal/online voting system, please contact us via soktp@mailbox.sc.edu!** We'd be happy to set up a quick call and provide you with more resources than this Wiki.

## Overall Structure

This website consists of two main components: the main page (with "Members", "Rush", and "Our Work"), and the Member Portal, with the following pages: home page, settings page; for applicants, the application; for actives/brothers, casting votes page, rushee endorsement page; for leadership, admin application viewer pages, creating voting sessions page, casting votes page, and modify chapter roster page.

## Backend Implementation

We used a Neon database to store our data, which includes user, application, and voting information. See prisma.schema file for more information.

For our API routing best practices, please refer to the following document: [Neon Standard KTP Website](https://docs.google.com/document/d/1oYeqAo4Gk4EOuQzgJ3KVOhxUPXj58uGe1F98iO7moRk/edit?usp=sharing)

If you don't have access, please contact the current Director of Technical Development or Infrastructure Chair.

## Results of the W25 Feedback Survey

The last sprint was dedicated to fleshing out the main home pages, building the beginnings of the Member Portal from scratch, and setting up user and authentication workflows from scratch. We used these features to run Beta Class Spring 2026 Recruitment with relative success (70 user accounts created).

At the conclusion of recruitment, we sent out a Google Form soliciting feedback from applicants who had accepted their bids (we didn't make an attempt to reach out to rushees who created an account but didn't apply, or applicants who were rejected). We also gave current Actives the opportunity to submit their feedback as well.

* ****Ease of Use and Visual Appeal:**** The portal is generally considered very easy to use, visually appealing, well-designed, and useful.
* ****Application Submission/Saving Issues:**** A common issue was that the application did not consistently save, particularly the essay portion, requiring users to retype content.
* ****Profile Navigation/Access:**** Finding one's own profile was initially confusing due to the lack of a description, and there is no direct link back to the home page once on the profile screen.
* ****Technical Improvements:**** Suggestions include fixing the dark mode state on refresh, adding an auto-save feature, and making the PDF of the bid accessible after viewing.
* ****Application Submission Clarification:**** One user suggested reiterating that submitting the application early will not affect attendance updates.

The biggest issue on the Brother/Exec side was the voting system: "it needs reworking, as it was described as "rocky," and respondents frequently had to reload the page to vote, causing some to miss voting for the next person."

Overall, another large concern that applicants had was with attendance submission issues. Essentially, once a user creates an application, an exec can add event attendance records to it, even after they submit. The concern was that the user wouldn't want to submit early (before the last event), because they would think that we couldn't modify event attendance after submission (which was not the case):

<img width="778" height="406" alt="Screenshot 2026-02-19 at 4 43 30 PM" src="https://github.com/user-attachments/assets/27019929-12ff-4bd7-b563-8c97e6ec8548" />

Note that 1 = Disagree, 5 = Agree on this form.

## For the Next Sprint

Along with below, the following ****needs**** to be changed for the upcoming Fall 2026 Recruitment Cycle:

* Removing the poker/chips assets and casino-style calendar bullet points on /rush and replacing them with the current theme
* Adding the new dates/times/locations to /rush
* Changing the Google Calendar dates/times on the subtitle of /rush
* Changing the Google Calendar date/time for the application deadline for when the user clicks the date/time on the box with the clock line art on their application saying "This application is due..."
* Adding more photos of us to the landing page, /rush, etc. of things like Beach Day, Formal, Spring 2026 Symposium, etc.
* Creating a new application (see "Multiple Applications" fix below)

### Future Bug Fixes

* __Multiple Applications:__ For Fall 2026, there needs to be an effort to "tag" every application from Spring 2026 as "S26" string or something, and then for Fall 2026 as "F26" and etc., just so the system should differentiate and that old applications don't appear in the Exec Viewer. But, there does need to be a process to keep all existing applications (for the feature below).

* __Having Existing Users Accessing New Application:__ Users who applied for Spring 2026 admission but were denied (and are still eligible) need to have a way to apply again (say, a button on the top right of the portal that says "Create New Application" or something)

* __Max 2 Applications:__ The Constitution states that rushees may only rush KTP at most twice. So, if their profile has two submitted applications already associated with it, it should prevent them from creating another one.

* __Automatically Creating Applications on Account Creation:__ This was a big issue for Pitch Night, giving endorsements, etc., if a user had only created their account during Info Night (but had not saved an application draft yet), then there was no way to write comments to their application since it didn't exist.

* __Correct Profile Feature Database Writing:__ When an applicant inputed their Grad Year or Major or etc, it would reflect on their app object but not on their user object in Neon. This is an issue because we should only be pulling from the user object once they receive bids.

* __Updated Exec Viewer:__ Right now it looks a little clunky, with profile pictures for comments not showing, the resume viewer a little difficult to work with, etc. The next version should honestly look the same as on the applicant's side, except on the right there is the comment section and on the left you can see the resume. Also, having the resume popup when you double click on it could be amazing (but I'm not sure if the package we install for that allows for it). 

* __Voting System:__ Most likely needs significant fixes or a big rework depending on how voting works for next semester (all-member voting or not). Also, cutoffs could be implemented, and there could be some way to see the final list of people who received bids/got waitlisted, etc.

* __Status Updates:__ Right now, when status is changed, it is available for the applicant to see (even at 2 AM). It could be a good idea to "delay" it being seen on the applicant's side until the status update email goes out in the morning.

* __Linking Profiles to /app/(site)/members Page:__ Right now, all brothers/execs are hardcoded into the /members page. Ideally, to prevent us having to update the website every semester, we can just pull all this info (name, year, major, headshot, likedin) from all the brother's accounts, so that the /members page can automatically generate.

* __Ambiguity Between Applicant, Pledge, and Brother Status:__ In modify-roster, there isn't a way to set someone as a pledge, and even if there was it would hide their application. In the future it could be worth adding features for a pledge user.

* __SVGs to Lucidie Files:__ Most of the line art (especially on the portal menu) was vibecoded through hard-coded SVGs. It could be really worth it finding actual assets online to use these for instead of hardcoded nonsense that no human could modify and might become outdated quickly.

### Future Refactoring Efforts

* __Fixing Spagetti Backend APIs:__ Towards the end of production, we were mostly using AI tools to create the API connections that we needed, which created a ton of redundant code that needs cleaning up.

* __Headers, Footers:__ There's at least two headers and two footer components in the filesystem (one for each not being used) that need to be deleted

* __File Management:__ There is a ton of files in the repository that need to be deleted or better sorted into files. There are components not in /components, assets not in /public, and the portal itself is very all over the place (it should be all under /app/portal)

### Potential Features to Implement on Next Sprint

* __QR Code Attendance:__ Instead of manually adding applicant's attendance, they could scan a generated QR code and it be added to their application (the "Automatically Creating Applications" bug fix needs to happen in order to do this)

* __Automated Emails:__ We thought about this during the W25 Sprint but didn't have time - essentially sending out an automated email every time application status changes (for example, if we change someone's status from Under Review to Interview, it would send a pre-written message out by the Vice President saying, Hi [Name], Congrats you got an interview", etc. This feature might cost money to implement. The other thing it that it would be really cool having a Company HTML Header on the emails we send out (think the emails you get when you've invited to interview for an internship that have images, graphics up top).

* __Pledge, Active Points System Tracker:__ Could be neat to have this so that pledges, actives can see how many points they have. You would need to create another page on the Executive Board's end allowing them to add points and events.

* __Alumni Database, Status:__ This could be where the alumni database is stored instead of a generic Excel file! And it could allow you to click on an alumni's email and draft a message. The other aspect of this is, what happens to someone's portal if they become an alumni? We currently have an "Alumni" status, but have nothing associated with it at the moment. Maybe a way for them to update their contacts? Maybe invitations to RSVP to Alumni Weekends? Who knows.

* __Different Types of Logins/Resume Bank:__ Ideally, we want some sort of "Login for Employers" feature on the auth/login where, once they enter in a code, they can see the resumes of every brother in the chapter (we already have a resume pdf associated with every user account).

* __Making Frontend Design For Landing Page Look Distinct:__ Right now they look pretty good, but honestly we can go really wild on design. Maybe have a team of people do a design rework for the landing page, /rush, etc. 3D elements, animated elements (like the title on /members), etc. The sky's the limit, and the more impressive the site looks, the better. There will also be a lot more photos of us to work with for this.

* __Expanding /clients (our-work) page:__ By then we'll have 7 projects to display, so the page needs to be expanded. Maybe there can be sub-pages for every project or semester of work? How are all the symposiums shown? How will upcoming clients for the current rush cycle be displayed? This page can for sure be taken to the next level, and it's going to be a really interesting challenge to see how.

* __Calendar of Events, RSVP:__ Could be worth doing this for Pledges, Brothers. Takes the burden off GroupMe/Discord. And hopefully there's some way to add these events to your personal Google/Apple calendar once you RSVP.

* __Link via Stripe to Pay Dues:__ Another option for brothers/pledges to click on that would route them to Stripe or Bankingcrowded. Maybe there's some notification system implemented where, if the portal sees that you haven't clicked on the link, it'll send you an email saying to pay dues?

* __Misc - Look at KTP Indiana Portal:__ They have a lot of random features, some of which we might need, but it's worth checking them out and seeing what they're doing. 

  * Website: [Indiana Website Documentation](https://www.ktpiu.com/docs) and go to "Website Technology Stack"
  * Repo: [Indiana Website + Portal GitHub](https://github.com/Aadvait-Hirde/KTP-Indiana/)


Good luck!



