Welcome to the Tilde wiki!

## Dev team guide 

There are a few conventions in play on our team. For now we are keeping things simple. Stuff is likely to change as the team grows.

### Rocketchat 

We have a channel. Please use it. If you have any technical difficulties or questions ask there, there are a bunch of people who can help.

### Issues

Please choose an issue from the team board: https://github.com/Umuzi-org/Tilde/projects/2 
There is a column named "Prioritised backlog. choose from here only". The highest priority tasks are at the top of that column.

When yo ustart working on an issue: 
- assign it to yourself
- make sure it is always in the correct column. Move it along as you go

### Agile meetings 

For now the team is small and there are too many other meetings going on. So we would like to avoid more meetings. But we also want all the info and accountability that we would get from agile meetings.

### Branching stratergy

Please make sure you are familiar with the feature branching stratergy. The overall stratergy we are using is actually a bit more complicated but you only really need to know about feature branching to get by.

Generally you'll want to do feature branching using `develop` as the base branch. Eg:

```
git checkout develop
git pull
git checkout -b "issue-123-build-profile-page"
```
When you make a PR then you will try to merge back into develop.

From time to time we will use a different base branch, in this case it will be specified on the issue. Eg:

```
git checkout something_else
git pull
git checkout -b "build-profile-page/123"
```

In this case your PR will attempt to merge into the something_else branch.

### Git naming conventions

We haven't always been strict about naming conventions on our git branches and PRs but that needs to change because the team is increasing in size.

PRs can be named like this: `#[Ticket_ID] PR description` Eg: `#123 improved review emojis`

Branches can be named like this: `short-description/issue-number` eg:  `git checkout -b oauth-migration/244`



