Columnist uses NPM workspaces for local development of common features (e.g., themes, packages) as well as local development of Columnist apps and starters.

In the root there is a `package.json` for common dependencies and to identify workspaces.

At the moment you'll find the following:

- `themes` for CSS framework specific functionality e.g., Bootstrap
- `common` for common functionality across apps e.g., Core
- `starters` for staters

And the following packages:

- Columnist Core at `./common/core`
- Columnist Bootstrap at `./themes/bootstrap`
- Columnist Stater at `./staters/starter`

## Development

To develop with the workspaces:

1. Create an app in the `./apps` or folder
2. Run NPM install in the `./` root folder
3. You can now use the local `./common` and `./themes` in your project.

## Packages

Packages `@columnist` organization. In each workspace, there are packages. The packages are named with the convention `@columnist/[package-name]` for easy reference in apps, e.g.:

- `@columnist/core`
- `@columnist/bootstrap`

Packages are published and versioned via NPM leveraging workspaces features ([see documentation](https://docs.npmjs.com/cli/v8/commands/npm-publish)).

To publish:

### Increment version

Use `npm versions` to numbers for all workspaces e.g.:

```
npm version v0.1.4 --workspaces
```

### Publish workspaces

Use `npm publish` to publish all workspaces e.g.:

```
npm publish --workspaces
```