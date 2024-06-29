## The Three Brunches Concept

The project can start width a `develop` brunch only. 
In this phase the version scheme 0.x.x is used and `develop` is the default brunch.

The main phase starting with version 1.0.0 used 3+ brunches.

- `master`
- `develop`
- `feature/...`

Usage: `feature/...` -PR->  `develop` -PR-> `master`

### 1. `feature/...`
- purpose: development of a new feature/bugfix/etc
- regular commits (also if not working or tests failed)
- nuget packages are published as x.x.x-alpha (using GitHub.com or internal server)
- pull request into `develop` (manuall review and/or automated verification)

### 2. `develop`
- purpose: collecting features/bug fixes
- nuget packages are published as x.x.x-beta (using GitHub.com or Nuget.org)
- pull request into `master`

### 3. `master` 
- purpose: provide releases
- nuget packages are published as x.x.x (using Nuget.org)

## Slimmed-down concept

...
