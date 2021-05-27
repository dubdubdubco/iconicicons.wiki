## Release steps

1. Update the icons in `src`
1. Update the version number in the `package.json` file and sub `package.json` files (`vue/package.json`, `vue3/package.json`, `react/package.json`)
1. Commit changes to GitHub
1. Create a new release on GitHub (packages will be [automatically published to NPM](https://github.com/Make-Lemonade/iconicicons/actions/workflows/npm-publish.yml))

## Manually publishing packages to NPM

**Note:** This should happen [automatically in a GitHub Action](https://github.com/Make-Lemonade/iconicicons/actions/workflows/npm-publish.yml) and should not need to be run manually. These instructions are for reference only.

1. Update the version number in `package.json`
1. Run `npm publish`
1. Repeat steps 1 + 2 for all sub-packages (react/vue/vue3)

* https://www.npmjs.com/package/@iconicicons/icons
* https://www.npmjs.com/package/@iconicicons/react
* https://www.npmjs.com/package/@iconicicons/vue
* https://www.npmjs.com/package/@iconicicons/vue3