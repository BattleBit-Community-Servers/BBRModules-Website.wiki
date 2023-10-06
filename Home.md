# BattleBit Remastered Modular API Website v2

These are notes about all the things we have to think about when doing v2.  
From this list will spawn tasks and issues.  
This is not a list of all the things the website will have, it's just considerations.

## Framework

The framework must change for v2 since v1 is a hodgepodge of different technologies wildly thrown together.  
Instead a central framework that does not fracture the website is required.

### Next.js
[Next.js](https://nextjs.org/) (hopefully with the [T3 Stack](https://create.t3.gg/))
* (+) combines backend and frontend
* (+) has fullstack typesafety (via tRPC, therefore types are always synchronized)
* (+) has lots of options for page optimization (SSG/SSR/ISG)
* (+) has prebuilt Discord auth (via NextAuth or Lucia)
* (+) has prebuilt Dockerfile
* (-) a little more complex

## Frontend hosting
* Container on own server
* * super simple
* * combined frontend and backend
* CF Pages
  * basically free
* Vercel
  * basically free
* AWS S3

## Backend hosting
* Container on own server
  * super simple
  * combined frontend and backend
* k8s on own server (maybe via k3s)
* Container on cloud (maybe via AWS Fargate)
* k8s on cloud (maybe via GCP or AWS)
* CF Workers
  * need application-level adjustments
  * basically free
* AWS Lambda (via [SST](https://sst.dev/))
  * need application-level adjustments
  * basically free
* Vercel runtimes
  * probably free

## To do:

More: https://github.com/orgs/BattleBit-Community-Servers/projects/3/views/1?query=is%3Aopen+sort%3Aupdated-desc

### General
* Switch to Next.js
* Switch to pnpm (npm is slow…)
* Module packs
  * Ability to link multiple modules together
  * Combined download as ZIP file

### Frontend
* Download count
  * only for the creator and moderators
* Current installation count from ModuleUsageStats
* Ability to star modules (like on GitHub)
* “My modules” page
* Fix link redirects to exclude the current domain
* Tags
* Modules list page
  * Put the page number in the URL
  * Improve search
  * Show total amount of modules
  * Better filters
  * Show modules in list instead of grid
    * maybe make this toggleable?
* Show transitive dependencies
  * If B depends on C, and A depends on B, then A transitively depends on C

### Backend
* Paginate properly via indexes (https://planetscale.com/blog/mysql-pagination)
* Improve search
  * maybe via MeiliSearch
* API keys
  * for easier update automation (eg. GitHub Actions)