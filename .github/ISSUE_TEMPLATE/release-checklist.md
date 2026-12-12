---
name: Release Checklist
about: Checklist for new Thrive releases
title: Release checklist for x.y.z.w
labels: outreach, project management
assignees: ''

---

Checklist for Thrive release (these should roughly happen in order):

- [ ] 9 days before release: check open PRs to see if any is close enough to done so that they can be pushed to be finished
- [ ] Ask on discord if people are up for a release podcast
- [ ] Mention on discord that feature freeze has started
- [ ] 7 days before release: merge open PRs from translations (first push all pending changes from [admin UI](https://dev.revolutionarygamesstudio.com/admin/translations))
- [ ] Run `dotnet run --project Scripts -- translation-progress`
- [ ] Run wiki content update: `dotnet run --project Scripts -- wiki`
- [ ] Make sure save upgrade steps are added (if save breakage is not planned)
- [ ] Make a release candidate and post on the community forums and discord (use DevCenter file hosting for the downloads)
- [ ] Upload RC also to beta channel on game stores (with [ThriveStoreScripts](https://github.com/Revolutionary-Games/ThriveStoreScripts))
- [ ] Post an announcement on Steam about the RC and upcoming release
- [ ] Post announcement on Thrive [translation project](https://dev.revolutionarygamesstudio.com/admin/translations) when deadline for translations is (2 days before the release at the end of the day)
- [ ] Post on Patreon about the RC
- [ ] Enable the auto comment on PRs about feature freeze
- [ ] Start drafting the release on Github
- [ ] Post the patch notes draft on discord so that devblog can start (make sure to collect latest commit messages after the last BOTD)
- [ ] Get someone (or our usual trailer guy) to start working on a trailer
- [ ] Make a livestream event on Youtube if there are probably enough people for it. Optional: make pre-stream questions for general audience (max 2 questions per person)
- [ ] Make high priority questions thread for the VIP patrons (max 7 questions per person), post on Patreon a general stream announcement and link the question threads
- [ ] Post the livestream link to our subreddit and socials
- [ ] Get someone to start writing the devblog
- [ ] 1 day before release: merge last small fix PRs
- [ ] Merge last translations PR (first push all pending changes from the translations website)
- [ ] Update patch notes in the Thrive repo (`simulation_parameters/common/patch_notes.yml`). Need to make sure all last changes since the RC are included in the final release notes.
- [ ] Run `dotnet run --project Scripts -- translation-progress`
- [ ] Update credits with `dotnet run --project Scripts -- credits`
- [ ] Update wiki content again with the update script (`dotnet run --project Scripts -- wiki`) if there were any changes after the RC to the wiki
- [ ] Add save upgrade step from RC to the full release (if save breakage is not planned)
- [ ] Add patch notes to the Thrive repo for the new release. Make sure last week's items are added (and also put into the GitHub draft)!
- [ ] Make sure trailer is making progress
- [ ] On the day of release: compile and upload builds to Github release draft
- [ ] Push the release version to the stable channel for game stores
- [ ] Publish the release on Github
- [ ] Update the launcher data on DevCenter to have the new version listed in the launcher
- [ ] Post general feedback thread on the community forums
- [ ] Publish the trailer on our Youtube channel
- [ ] Publish the devblog
- [ ] Post the devblog (and trailer) on our subreddit
- [ ] Post on steam. Needs an 800x450 preview image
- [ ] Post on Itch. Can copy-paste the first part of the devblog and link the rest
- [ ] Link the release on Github to the devblog and link the trailer in the devblog
- [ ] Post @everyone announcement with the devblog on community Discord (make sure to do it at a time when Americans are awake)
- [ ] Make sure the announcement is posted on the community forums (https://community.revolutionarygamesstudio.com/c/announcements/5)
- [ ] After the release: turn the auto comment to Github off
- [ ] Set vertical stream layout on YouTube *when starting the stream* (so that mobile viewers don't have a terrible time)
- [ ] Have the release livestream
- [ ] Post the 1:1 aspect ratio and tall aspect ratio trailer cuts on Instagram and Youtube shorts for more visibility (they should start visually interestingly immediately)
