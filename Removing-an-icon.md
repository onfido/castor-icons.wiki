Before contributing be sure to be familiarised with the process of [making a change](../blob/main/CONTRIBUTING.md#make-a-change).

Removing an icon is only a matter of removing a mapping from `src/icons.json` file.

If it was a custom icon, you will also need to remove the SVG file.

It will _always_ be a breaking change if that icon was previously released. Upon marking it as breaking, please include also a guide if an alternative is to be used.

Example PR: https://github.com/onfido/castor-icons/pull/66

Example commit indicating a breaking change with a guide to use alternative icon: https://github.com/onfido/castor-icons/pull/66/commits/11f5511103d2064a552619c3dca72f931ce6f186

Please note that even not enforced, however recommended is to either remove individual icons with separate PRs, or at least group the logical ones. This is because we do auto-generate a [CHANGELOG](../blob/main/CHANGELOG.md) based on commits.
