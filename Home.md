# Reddit Emblem Maps v2
[[ Reddit Emblem Maps website]](https://redditemblem.github.io/)
[[ Reddit Emblem API repository ]](https://github.com/redditemblem/RedditEmblemAPI)
[[ "Team Example" Google Sheets ]](https://docs.google.com/spreadsheets/d/10OGJGY4RcLemNcdoGVTrwoc6qJQyv5ONMK09VUyFptc/)

## Get Started

Welcome! This wiki is designed to assist you in setting up your team's Google Sheets workbook to be compatible with the Reddit Emblem Maps web application. For your convenience, there is an ["Team Example" workbook](https://docs.google.com/spreadsheets/d/10OGJGY4RcLemNcdoGVTrwoc6qJQyv5ONMK09VUyFptc/) to review alongside the documentation.

It is recommended that you start with the [Units](https://github.com/redditemblem/redditemblem.github.io/wiki/Units) page.

## Highlights
##### Smoother Deployment with JSON Configuration
The original map was not built with expansion in mind and had to have large chunks of code rewritten for every new team it was adapted to. This process took up to a month of development time or more and was the driving reason that I quit accepting requests from upcoming teams. Version 2 sports configurable JSON files that map desired values to worksheet cells, meaning custom development is not required to get a team running.

##### Universal Interface
Individual maps allowed for UI customization on a team-by-team basis, but they also meant that bug fixes didn't carry across. Having a universal interface allows all teams to receive updates simultaneously. Plus, like every worthwhile website, it has a dark mode!

##### Error Messages
The feature that nobody asked for, but everyone wanted. The API returns meaningful error messages to help you debug your sheets.