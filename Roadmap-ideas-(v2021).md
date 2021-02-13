Collection of ideas for the FreeFlarum development.

# Features
- Forum directory/listing
  - See a list of forums that opted to be listed.
  - Sort by popularity, date of creation, activity, categories, rank, points, etc...
  - Ability to bump forums - get points and recalculate forum stats to get more (eg.: get points on average amount of registered users)
    - Bumping is allowed every 24 hours
- Bonus points for people who donate
  - Forums with higher points appear higher on the forum list.
  - This means that points are added to the rank - sort by rank.
  - People who donate over a certain amount of money (20€?) will be able to use the local storage option in FoF Upload for easier file sharing, with a set file limit (eg. 6 MB?)
- Faster forums for non-European Flarum users.
  - China
  - US 
  - Turkey
  - Australia
- Translated FreeFlarum service
  - Chinese
  - Spanish
  - French
  - Slovak
  - Czech
  - Dutch
  - Russian (possibly)
  - Also accept community translation suggestions to improve
- Other localizations. For example, Chinese may have specific requirements. For example, URI transposing, search using UTF-8, login using phone number instead of email, etc. 
- New forums can import existing Flarum forum (database + avatars)
  - Deal with malicious data (detect if it really is a Flarum database, trim unused data, check for malware or malicious data, etc.)
  - If the implementation will be too complicated or barely possible, we might leave this feature out.
- New forums have preconfigured Facebook, Google, Twitter and/or Discord social auth (is it even possible? - many services require terms of service and privacy policy URLs, which should be forum-specific)
- Extended forum settings:
  - Ability to choose between none, strict or lax (default) samesite cookies - current option disallows people to login to FreeFlarum forums from an iFrame
  - Extension specific settings (type of sitemap, whether or not to allow local file upload - see donation part, etc.)
- Ability to setup a test forums - test forums are purged once every week
- Ability to choose from forum templates during registration

# Technical debt

_(Anything that improves development speed and quality.)_
- Remove current single server scaling limit
- Better code readability for sections:
  - [...]
- Out of the box development environment for new contributors
- Full test coverage
- Automated CI/CD 
- FreeFlarum control panel uses REST API under the hood