What's most important to discuss in this meeting?


Progress made so far:
Andrew:
- Local clone
- Deployed on Zeet
- Failing at runtime due to DB issues
- Investigating mongodb
- Blocked on configuration

Lawrence:
- Bought a linode, forked repo, installed dependencies, just worked the first time

Sameer:
- Dev environment running

Jason:
- Similar
- Added a “Progress Forum” config option

**Major Issues:**
- DB not working // posts not working
- Sameer has posts working locally
- Production deploys/builds aren’t working
- Production credentials are opaque

**Things people need to hack on:**
- Andrew hacking on production build process
- Local features work as intended
- Investigating forumType checks
    - Easiest option short term: just pretend we’re EAForum and change all of the conditionals


**Questions we have for LW Forum:**
- Can we find a contact for a sysadmin at EA Forum?
- Are you interested in maintaining the ability to have multiple forums? If we migrated the conditional `FORUM_TYPE` references into a global configuration file, would you be interested in merging that Pull Request?



**Action Items**
- Ask LW the `questions we have for LW Forum`
- Get in touch with a sysadmin/dev at EAForum (Jason)
- Deploy production using docker w/o error
