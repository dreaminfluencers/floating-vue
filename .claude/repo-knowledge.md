# Repo knowledge (maintained by /ticket)

- main holds the published Vue 2 package @dreaminfluencers/floating-vue@1.0.1 exactly as it sits on
  GitHub Packages: prebuilt `dist`, its `src`, LICENSE and README. There is no build, no lockfile and
  no devDependencies, so do not build or publish from here. Our Nuxt 2 apps install the package from
  the registry, not from this repo; changes here only matter for Vanta's and Dependabot's repo scans.
- The upstream Vue 3 monorepo that used to be on main (and its pnpm-lock.yaml, the source of the old
  Dependabot alerts) is still in git history and on the `upstream` remote if it is ever needed.
