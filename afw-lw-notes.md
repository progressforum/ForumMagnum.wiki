# Below are my in-progress notes on LessWrong's architecture
## Homepage
  * Recommendations: Some kind of recommended posts for everyone to read
  * Recommended Posts
  * Latest Posts
  * Recent Discussion
  * Curated Posts
## Navigation
  * Concepts
  * Library: Some sort of "Start Here" concept
    * Start Here
    * Best Of: We should have this eventually, so might be worth building it, redirecting the link somewhere, and hiding it from the sidebar (to make it easier to inherit upstream changes)
  * Community (Reverse chronological listing of most recent 5)
  * All Posts
  * Subscribe
  * Open Questions/Shortform
  * Contact
  * About
  * FAQ
  * Donate

## /Concepts
  * LW Tag hierarchy. We should have tags for filtering and prioritize building a tag hierarchy, but it should not be a launch blocker. I suggest we settle on 6 high level tags (since that's how many LW Has, I assume it will present the fewest issues long term) to implement, build the /concepts page with just those 6, and hide it from the sidebar until we have a better idea of the right tag hierarchy. 
## /Library
  * Links to Sequences. I anticipate we will use this concept, but not that we'll have many ready to go at launch. I suggest we create some sort of Intro/Start Here sequence that we link to for now
## Community
  * Map with filtering on groups, events, people
  * Global Events
  * Nearby Events
  * Online Groups
  * Local Groups
  * Resources (some help for people looking to get involved in community)
  * Event and group listing
### Event Listings
  * Date, time, location, contact, affiliation, external link
  * Add to Calendar
  * RSVPs if requested by host
  * Guest list
### Group Listings
  * Location, Affiliation, External Link

## /AllPosts
  * Reverse Chronological by day, sorting configurable
    * Front page posts
    * Personal Blogposts (I think this just means all posts)
    * Shortform (A separate type of post that EA places in the sidebar nav)
    * Wiki/Tag page edits and discussion
### Posts

## /questions
  * Looks like a subtype of post that gets a special tag and pushed into this feed
  ### Question Listings
  * Ability to "review" the post (may be a post feature)
  * Comments allow you to post an answer, ask a related question, or comment

## Other Assorted Notes
  * We should not launch with Intercom, but we should anticipate adding it
  * Even settling on a minmal set of launch features, we are going to be blocked on content. We need FAQs, an about page, a contact page, at least a lightweight explanation of tagging if we plan to let users drive that, and most importantly, some clear content guidelines. We don't need to be incredibly strict or enforce them rigidly, but we should be clear about what we expect to be in the content.