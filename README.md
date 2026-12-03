Simple calendar website using [FullCalendar](https://fullcalendar.io/), [Nuxt](https://nuxt.com) and GitHub Pages.

Learn more about GitHub Pages at https://pages.github.com and the official
documentation https://docs.github.com/en/pages.

---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [GitHub CI](#github-ci)
- [Building locally](#building-locally)
- [Did you fork this project?](#did-you-fork-this-project)
- [Troubleshooting](#troubleshooting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## GitHub CI

This project's static Pages are built by [GitHub CI][ci], following the steps
defined in [`.github/workflows/nuxtjs.yml`](.github/workflows/nuxtjs.yml)

## Building locally

To work locally with this project, you'll have to follow the steps below:

1. Fork, clone or download this project, e.g.: `git clone https://github.com/i01/agzcal.git`
2. Change to project directory: `cd agzcal`
1. Install dependencies: `npm install`
1. Generate database migrations: `npm run db:generate`
1. Push the schema to the database: `npm run db:push`
1. Generate and preview the website with hot-reloading: `npm run dev` or `nuxt`
1. Add content
1. Build the website for production: `npm run build`
1. Run the production build: `npm run preview`
1. Clear all built files: `npm run clean`

Read more at Nuxt's [documentation](https://nuxt.com/docs/getting-started/introduction).

## Did you fork this project?

If you forked this project for your own use, please go to your project's
**Settings** and remove the forking relationship, which won't be necessary
unless you want to contribute back to the upstream project.

## Troubleshooting

1. `EBADENGINE` warnings in combination with `gyp` errors: That probably means
that your `node` version is too old. You might have to upgrade `node` in this
case.

2. If you want to deploy the application under a specific path, add it as
[baseURL](https://nuxt.com/docs/4.x/api/nuxt-config#baseurl) to
[`nuxt.config.ts`](nuxt.config.ts) accordingly.

[ci]: https://docs.github.com/en/actions/get-started/continuous-integration
[Nuxt]: https://nuxtjs.org/
[install]: https://nuxtjs.org/guide/installation/
[documentation]: https://nuxtjs.org/guide

----
