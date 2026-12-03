# App Store releases

Shared policy for every coding agent working for Naren (Claude Code, OpenCode, any
other), for every project that ships through App Store Connect. Same rules as
[`project-tiers.md`](project-tiers.md): this file is the source of truth; edit it
here and push.

## Never wait on beta app review

Apple's beta app review (needed before external TestFlight testers get a build)
covers only the **first build of each version**. Later builds of an approved
version are approved as soon as they're added to an external group.

So whenever a version **x.y.z** is submitted for App Store review:

1. In the same pass, upload a build of **x.y.(z+1)** to TestFlight. It can be the
   same code as x.y.z with only the version bumped; its job is to clear review.
2. Submit that build for beta app review.
3. Add it only to the external group Naren uses for that app.

When real x.y.(z+1) work is ready, its builds go out immediately with no review
wait. The only wait Naren accepts is App Store review of x.y.z itself.

Notes:

- Naren submits versions for App Store review. Agents do the TestFlight upload
  and the beta-review submission.
- Follow the project's own build-number scheme for the extra build.
- What to Test / release notes: only text Naren provides.
- Apps whose version never changes (TestFlight-only apps with a fixed version)
  need this once at most: after the first approval every build is pre-approved.
