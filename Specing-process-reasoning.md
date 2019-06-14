This document explains the reasoning behind our spec'ing process.

# Scenarios

First we should capture the typical scenarios and how often it happens.

| Scenario | Frequency |
|--|--|
| Devs need to see what properties to add when implementing feature | Every feature x5 |
| PM/dev needs to review the proposed property additions to the schema | Every feature |
| Feature's properties needs to be added to public schema docs | Every feature |
| Dev codes up feature, then we change the spec and dev needs to re-update their code | Some features x5 |


## Old system where the issue is the spec

| Scenario | Easiness |
|--|--|
| Devs need to see what properties to add when implementing feature | Easy |
| PM/dev needs to review the proposed property additions to the schema | Medium (tough to see impact to overall schema) |
| Feature's properties needs to be added to public schema docs | Hard |
| Dev codes up feature, then we change the spec and dev needs to re-update their code | Hard |


## Merge pull requests when schema approved

If we merge the pull request immediately after approved and don't provide tooling, it becomes really hard to see what properties were actually added for a feature.

| Scenario | Easiness |
|--|--|
| Devs need to see what properties to add when implementing feature | Very hard |
| PM/dev needs to review the proposed property additions to the schema | Easy |
| Feature's properties needs to be added to public schema docs | Easy |
| Dev codes up feature, then we change the spec and dev needs to re-update their code | Easy (keep track of commit implemented, can see diff) |


## Merge pull requests when schema approved + tooling

Same as above but we add tooling to be able to view all affected schema changes based on the feature #'s inputted into the schema

| Scenario | Easiness |
|--|--|
| Devs need to see what properties to add when implementing feature | Easy (but requires us building tooling) |
| PM/dev needs to review the proposed property additions to the schema | Easy |
| Feature's properties needs to be added to public schema docs | Easy |
| Dev codes up feature, then we change the spec and dev needs to re-update their code | Easy (keep track of commit implemented, can see diff) |


## Merge pull requests only once feature is fully coded everywhere

We keep the pull request open until all platforms have implemented it, and then we merge

| Scenario | Easiness |
|--|--|
| Devs need to see what properties to add when implementing feature | Easy |
| PM/dev needs to review the proposed property additions to the schema | Mostly easy (can't see interplay of other new features) |
| Feature's properties needs to be added to public schema docs | Easy |
| Dev codes up feature, then we change the spec and dev needs to re-update their code | Easy (keep track of commit implemented, can see diff) |