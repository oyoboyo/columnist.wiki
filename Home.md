# Introduction

Columnist is an open source Next.js starter for self-publishing. 

Far from just another blog starter, Columnist was designed for **creators. Building on the exceptional DX of Next.js, the starter offers scalability and ease of use for writers and their readers.

# Index

- [Starter](https://www.notion.so/Starter-3202504417f544029f0939f629c7b309)
- [Core](https://www.notion.so/Core-fc574dc9a504454f874fb00249192c0b)
- [Themes](https://www.notion.so/Themes-8c5938b572d142dda410f3c5a522ce9b)

[Workspace](https://www.notion.so/Workspace-11d9058de53a4b409a9ec8fb6b7b8a8c)

# Getting started

Getting started is simple:

## Setup

Clone the repository:

```markdown
Git clone git@github.com:oyoboyo/magazine.git
```

From the directory, Install dependancies:

```markdown
npm install
```

Run the project locally:

```
npm run dev
```

## Customize

Make the site your own:

- Edit `columnist.config.js` to configure features e.g., brand, menu, social, etc.
- Edit `src/styles/custom.scss` to customize style, e.g., type, colors, etc.

[Learn more](https://www.notion.so/Starter-3202504417f544029f0939f629c7b309)

## Create content

Populate `content` with files and folders to publish pages, articles and collections:

- Start by adding `*.md` files to the content folder e.g., `content/about.md`
- Organize content in collection by adding files to a folder e.g., `content/articles`
- Use folders to build structure; add front matter to add detail
- See your content live on your local Columnist site

[Learn more](https://www.notion.so/Starter-3202504417f544029f0939f629c7b309)

## Go live

Publish your site to [Vercel](https://vercel.com/) or another compatible  Next.js host to go live.

# How it works

Basically, Columnist is a Next.js starter, with a focus on generating static content from Markdown (and looking good).

Columnist is documented for developers, but briefly:

- A Next.js catch all route matches the structure of the `content` folder
- Folders or `*.md` in the `content` folder generates routes in `getStaticPaths`
- Content is parsed by Columnist in `getStaticProps` and rendered as static pages
- Create structured content in `content` and get a static site (with matching structure)

# Structure

Columnist features are broken out into a few packages to help keep repositories clean:

## Starter

Columnist Starters are designed to abstact away development (to let creators focus on content). 

In a starter you’ll find:

- **Content:** sample ****content as example to get you started can be found in the `content` folder
- **Pages:** a home page, and Next.js catch all route have been provided in `src/pages`
- **Components** at `src/components` (components can be added, or overidden from theme)
- **Styles** at `src/styles` to be customized or extended

<aside>
👉 **Note:** This is the first starter but there will be others with different themes, and features — stay tuned.

</aside>

## Core

Core Columnist functions have been packaged `@columnist/core` to include:

- Services for walking a file system for processing content (e.g., Markdown)
- Utilities for processing text and other common tasks
- Generic default components i.e., those not “themed”

## Themes

Meanwhile components and styles are packaged in themes:

- Seperate packages e.g., `@columnist/bootstrap`
- defined by a style framework e.g., Bootstrap
- and including the default components