# GitHub

- [Welcome](#our-github-organization)
- [Gaining Access to GitHub](#gaining-access)
- [Billing](#billing)
- [GitHub Team Plan](#github-plan)
- [Project Resources](ProjectProcess.md)
- [Internal Processes](ProjectProcess.md/#internal-processes)

## Our GitHub Organization:

- Name: “Rutgers UOES - Emerging Technology”
- Link: [https://github.com/RutgersGRID](https://github.com/RutgersGRID)

We have the following details listed for our profile:

- Email: “[emtech@uoes.rutgers.edu](mailto:emtech@uoes.rutgers.edu)”
- URL: https://uoes.rutgers.edu/services-we-provide/emergent-technology

47 of our 200 repositories are open to the public (as of 3/12/25).

## Gaining Access

To gain access you will need to:

- Create a github account
- Ask your supervisor (or Maka) for an invite and give them your GitHub username.

## GitHub Plan

We currently are using the Team plan. Because we are educational and non-profit, we’ve been given 100 free Team seats - the cost would otherwise be $4/person/month.

### **(Extra) Team feature highlights include:**

- Protected branches
- Code owners - can require approval to change specific code
- Schedule reminders
- Auto assign code reviews
- Environment secrets protection
- Pages and Wikis - these let us host documentation and (simple) websites.
- Ability to assign multiple users to a ticket
- Notifications for security vulnerabilities
- Auto pull-requests to correct vulnerabilities
- Auto-pull requests to update out-of-date dependencies
- Require a number of reviews before allows branch changes
- “Standard Support”


## Billing

Rick's email address is listed as the primary contact for billing, though Yuri and Maka should also get any mail related to billing.

No mail is expected as we don't currently pay anything for the service.

### Billing History

Rick created the organization around 2011 and paid for “GitHub Bronze” until around 2014. At that point, an educational coupon was enabled that converted us to a free service. 

At some point later, our "Bronze" plan was converted to a "Team" plan.

We get 100 total seats, and about 35 have been used (at this time -- 3/12/25).


### Potential things to change:

- The icon/avatar is one from RU Makerspace. We should probably replace it with something like the GRID Lab logo.
- Remove the gravitar email links to Rick's old DCEO address. We could just remove it.

#### Renaming the RutgersGRID Organization entirely

Currently the display name is “Rutgers UOES - Emerging Technology” but we're still using the "RutgersGRID" organizational name (appears in all URLs). 

This can be changed but will break a few things. [Details available here.](https://docs.github.com/en/organizations/managing-organization-settings/renaming-an-organization)

##### Potential Problems with renaming RutgersGRID:

- Links to the org (https://github.com/RutgersGRID) will no longer work.
- API calls that use the old name won’t work (they’ll return a 404).
- Someone else could claim the RutgersGRID org name.
  - If they do, and they happen to create repo with a name that matches our of our repos, their link will override our link (new RutgersGRID/repo-name would overwrite our old RutgersGRID/repo - visitors would go to the new one, not our old one)
- Public Repos with actions on GitHub Marketplace or lots of clones have their owner/repo names retired (can’t be reused) permanently.
- Projects linking to packages or container images stored as GitHub Packages may break after a name change.
- Packages or container images stored as GitHub Packages that are public and have 5k downloads will also have the owner/package-name retired (can’t be reused) permanently.
  - *If we create a new RutgersGRID so we still “own” the name, we just wouldn’t use it to do new work, which would mean that last bullet point can’t happen.*

##### Renaming Conclusion

Pros of changing:

- Name (more closely) matches our real world org name

Cons of changing:

- Will break (older) links to the main org page or repos.
- Someone may be confused by the mismatch in name and URL

I don’t know how many people will actually even notice it says RutgersGRID here instead of something else. I supposed it could confuse someone expecting “UOES” or “GRIDLab” but how many people do we directly connect? Plus, if you end up on the Rutgers GRID org page, it still says “Rutgers UOES - Emerging Technology” at the top.

Unless it’s required by a command from above, we are not making the organization name change at this time.

### Team Seats

From time to time, the list of those who are using team seats may be audited. 

The team should always include:

- full time emergent technology staff 
- part time emergent technology staff
  
Additional team members may include:

- outside contributors (if access is needed)
  - this may include student and part time workers of outside stakeholder partners (for example, if we are working with another Rutgers unit and they ask us to oversee student work on a shared project)
  - student interns
  - student researchers
