Columnist starter is a Next.js starter that lets creators focus on content.

# Content

Easily add and organize content with Columnist:

- Add Markdown files to the `content` folder in the starter
- Organize content in folders e.g., `content/articles`
- Nest folders to build structure e.g., `content/books/[title]/chapters`
- Content appears on your site, at a route matching the folder structure

Columnist has been designed to be intuitive (really, just add content), but as you dig in to the stater there are some core abstractions to note:

## Documents

Documents (or docs) are the processed output of a Markdown file. 

To create a document:

- Create a Markdown file in the content directory e.g., `content/about.md`
- Add required front matter and Markdown content (see example)
- The document will appear at the corresponding route e.g., `/about`

**Note:** Documents can be created from a folder. Both `content/about/index.md` or `content/about/` will create a site route.

**Example:** required document front matter

```yaml
---
title: About
---
```

## Articles

Documents are *unopinioned*, they can be part of a collection or just represent a page. 

Articles on the other hand are documents as part of a collection. To create articles:

- Create Markdown file(s) in a folder e.g., `content/articles/[title].md`
- Add required and optional front matter and Markdown (see example)
- Articles will appear in a collection at `articles` and as a page at `articles/[title]`

**Example:** article front matter

```yaml
---
type: article
date: 2021-01-01
title: Build better habits
summary: Struggling to make new habits stick? Follow these 5 key steps to build better habits in 2022.
image:
  src: /images/habits.jpeg
  alt: A young woman looks at her watch, appearing stressed
  caption: New habits take time
author: Tim Wong
tag: habits
---
# Markdown
```

**Meta data**

While article front matter is optional, many of the above data points enhance reader experience, accessibility, and SEO. 

Here is how article meta data is used:

| Property | Type or format | Use | Meta tag |
| --- | --- | --- | --- |
| type | string (lowercase, no spaces) | displayed in collections and article pages, filtering, and conditionals logic |  |
| date | YYYY-MM-DD | displayed in collections and article pages, and sorting |  |
| title | string | displayed in collections and article pages | title |
| summary | string | displayed in collections and article pages | description |
| image | object | displayed in collections and article pages |  |
| src | path relative to public folder |  |  |
| alt | string |  | alt |
| caption | string (optional) | displayed below image |  |
| author | string | Displayed in collection lists, article page |  |
| tag | string (lowercase, no spaces) | displayed in collections and article pages, filtering, and conditionals logic |  |

**Note:** Additional data can be added and leveraged in custom templates.

## Collection

A folder that contains multiple `*.md` files is processed as a *collection.* A collection is a group of documents, of a given type (e.g., posts, books, podcasts) established by folder structure. 

To organize content in collections: 

- Create folders e.g., `contents/posts`, `content/books` or `content/podcasts`
- Create Markdown files in each folder to build collections
- Columnist will render collections at each route e.g., `posts` , `books`, `podcasts`

## Collections

Often when we structure content we have documents that have children e.g., `content/books/[title]/chapters`. 

To create a parent document with a child collection: 

- Create a parent folder with an `index.md` e.g., `content/books/[title]/index.md`
- Create a child folder for a collection e.g., `content/books/[title]/chapters`
- Columnist will render the book and tease it’s chapters at the book route e.g, `books/[title]`

**Multiple collections**

In some cases a document has multiple child collections. 

You might have for example:

- A magazine issue e.g., `content/issues/[title]`
- With features e.g., `content/issues/[title]/features`
- And other types of content e.g., `content/issues/[title]/interviews`
- Columnist will render the issue at  `issues/[title]` with all child collections (articles teased and grouped by collection).
- Columnist will render collections at each route e.g., `issues/[title]/interviews`

**Columnist** has been designed to handle various content strutures without being opinionated. This lets you focus on keeping content organized as you see fit.

# Pages

Columnist is built on Next.js, and makes use of pages to define routes. In the `pages` directory of the starter you'll find Columnist starter pages. 

Columnist pages use the `Head`, `Page`, and `Section` components for structure, and `Articles` (or other custom components) to render documents.

**Example:** an example article page using Columnist components 

```jsx
import Head from "next/head";
import { Page, Section, Article } from "src/components";

export default function ExamplePage({doc}) {
  return (
    <Page header="bar" >
      <Head>
        <title>{doc.title}</title>
        <meta name="description" content={doc.title} />
        <meta property="og:title" content={doc.title} />
        <meta property="og:description" content={doc.summary} />
      </Head>
      <Section name="article-detail" style="column">
        <Article content={doc} style="detail"/>
      </Section>
    </Page>
  )
}

{/* getStaticPaths, getStaticProps... */}
```

**Note:** for additional reference on `next/head` read the [documentation](https://nextjs.org/docs/api-reference/next/head).

## Catch all

Columnist uses a Next.js catch all at `src/pages/[...all]` to handle content.

This page leverages `@columnist/core` services to:

- Get `...all` path parameters from directory `content` in `getStaticPaths`
- Get document, collection, and collections, from parameters in `getStaticProps`
- Render the article, collection, and collections with components

### Article

When a document exists the catch all displays the document as an article:

- Using the `Article` component
- With `style="detail"` to show the document detail

### Collection

When a collection exists, (e.g., `content/articles`) content is rendered as a collection: 

- By mapping the articles in a list with the `Article` component
- With prop `style="teaser"` to display the document teaser

### Collections

When multiple collections exist, the collections are mapped to render each collection in it’s own section:

- Leveraging the `Section` component for style and titling of each collection
- Using the `Article` component to render teasers

## Home

The website home page at `src/pages/index.jsx` gets all content from the `content` directory, in `getStaticProps`.

The home page is devided into sections:

### Articles

All documents on the site are passed as a prop and:

- Mapped in a list to render the `Article` component with `style="teaser"`
- Configurable in `columnist.config.js` to limit amount (`home.list.limit`)

# Components

## Page

The page component establishes the DOM structure acting as a wrapper for content. The page renders the page `<head>`, `<header>`, `<footer>`, with content rendered in the `<main>` element.

**Props**

The page component takes prop:

| Property | Type | Example | Descriptions |
| --- | --- | --- | --- |
| header | string | “bar", “hero" | Set the header style for the current |

### Head

The page component uses the Next.js `Head` component to establish page meta tags, site icons, and added scripts (e.g., Google Analytics).

**Configuration**

The head can be configured in `columnist.config.js` in object `head` as follows:

| Property | Type | Example | Descriptions |
| --- | --- | --- | --- |
| GoogleAnalytics | string | “UA-XXXXX-Y" | Adds Google Analytics tracking to the site <head> |

### Header

The page header includes primary branding and navigation e.g., logo, name, tagline, menu, etc.

**Configuration**

The header can be configured in `columnist.config.js` in the `header` constant:

| Property | Type | Example | Description |
| --- | --- | --- | --- |
| options | object |  | Optional header features |
| options.logo | boolean | true, false | Display brand logo? |
| options.name | boolean | true, false | Display brand name? |
| options.tagline | boolean | true, false | Display brand tagline? |
| options.cta | boolean | true, false | Display call to action? |
| cta | object |  | Call to action |
| cta.button | string | “Subscribe" | Button text |
| cta.url | string | - “/subscribe"
- "https://www.oyoboyo.com" | Relative path or URL |
| menu | array |  | Array of menu items |
| menu[item].title | string | “Articles" | Menu item title |
| menu[item].url | string | “/articles", "https://www.oyoboyo.com" | Relative path or URL |

### Footer

The footer provides secondary navigational features, e.g., social links.

**Configuration**

The footer can be configured `columnist.config.js` in the `footer` constant, as follows:

| Property | Type | Example | Description |
| --- | --- | --- | --- |
| social | array |  | Array of social icons, links |
| social[item].name | string | "LinkedIn" | Platform name (optional) |
| social[item].url | string | "https://www.github.com/oyoboyo" | Channel URL |
| social[item].Icon | component | FiLinkedin | An icon imported from React Icon |
| menu | array |  | Array of menu items |
| menu[item].title | string | “Articles" | Menu item title |
| menu[item].url | string | - “/articles"
| "https://www.oyoboyo.com" | Relative path or URL |

## Section

The section component provides a wrapper for page sections (using the `<section>` element to build page structure. 

**Props**

The section component takes the following properties:

| Property | Type | Example | Descriptions |
| --- | --- | --- | --- |
| name | string | “articles” | Added as a class (lowercase) |
| title | string | “Articles” | Added as a heading |
| style | string | a. “column", b. “narrow", c. “wide" | a. Good for text and lists (default), b. Good for simple block forms, c. Good for large feature areas |

## Article

The article component provides a component to render a document as an article on the site (in different styles).

**Props**

The article component takes the following properties:

| Property | Type | Example | Descriptions |
| --- | --- | --- | --- |
| content | object | See below | Takes a doc object, and renders an article |
| style | string | a. “teaser”, b. ”detail” | a. Teases the article, for use in a list, b. Renders the article in detail |

**Example:** doc object (as processed from Markdown)

```jsx
const doc = {
  params: [ "articles", "example" ],
  slug: "example",
  route: "/articles/example",
  type: "article",
  date: "March 31, 2021",
  title: "Example",
  summary: "Example of a summary",
  image: {
    src: "/images/example.jpeg",
    alt: "Example of alt text",
    caption: "Example of caption"
  },
  author: "Xavier Apple",
  tag: "Example",
  wordCount: 700,
  readTime: 4,
  html: "<div>example...</div>"
}
```

# Style

Columnist can be themed and branded.

## Brand

The site logo, name, tagline, etc. can be easily configured in `columnist.config.js`.

**Configuration**

In the `brand` constant:

| Property | Type | Example | Description |
| --- | --- | --- | --- |
| name | string | “Columnist” | Brand name for the header |
| tagline | string | “Content for creators” | Brand tagline for the header |
| logo | string  | “/graphics/logo.svg" | Path to file (in public folder, or elsewhere) |
| domain | string | “www.oyoboyo.com” | Site URL |
| contact | string | “info@oyoboyo.com” | Contact address for the footer |

## Logo

The site logo can also be replaced at `public/graphics/logo.svg`. 

- The default logo is a `500 x 500 px` square icon `*.svg` file

## Icons

Favicon have been included for a range of devices:

- The starter favicons can be changed by replacing the files under `public/favicon`
- To generate favicons we recommend [https://realfavicongenerator.net/](https://realfavicongenerator.net/)

## CSS

Columnist uses SCSS and Bootstrap for style ([React Bootstrap optional](https://react-bootstrap.github.io/)). To customize:

- Edit or add default Bootstrap variables to `src/style/custom.scss`
- Add additional SCSS files (and import them to `src/style/index.scss`)

**Note:** Read [Bootstrap documentation](https://getbootstrap.com/docs/4.0/getting-started/theming/) for more information on customizing Bootstrap.

# Configuration

The configuration file at `columnist.config.js` handles various site constants for components or pages, e.g., brand, head, header, etc. (**note:** add constants as you need them).

**Constants**

| Const | e.g., |
| --- | --- |
| brand | name, tagline, logo, etc. |
| head | GoogleAnalytics |
| header | options, cta, menu, etc. |
| footer | social, menu |
| home | limit |

**How it works**

- Configuration is passed to a `Config` context in the `src/pages/_app.js` file
- This `config` object contains constants used in the theme
- Theme components can import config using the `useConfig` hook
- Page variables can be imported directly, e.g., import `home` to use in `src/pages/index.js`