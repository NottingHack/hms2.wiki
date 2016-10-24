# Technologies

The HMS2 frontend is based on Foundation Sites 6. Foundation's SASS stylesheets are compiled along with custom SASS to produce the final stylesheet.

No decision is currently made on client scripting technology. Foundation requires jQuery, but as we have no custom scripting at the time of writing we have not decided whether to use JavaScript, ES6, TypeScript or something else.

# Guidelines

Backend developers can feel free to produce dirty, unstyled markup to get things working. At least one frontend dev enjoys tidying up such things.

When you are trying to style things, you should adhere to the following guidelines:

## Use the layout

Almost all pages should use the standard layout template. This provides the header, navigation, footer and user information elements, and also functions when the user is logged out (hiding the main navigation and providing login/register links). If you need something else for a special purpose, consider carefully as a proliferation of layouts is an unpleasant maintenance situation.

## Use HMS CSS first

Over time we will be building up an increasing number of specialised CSS classes for HMS's style. Check these first! There will be some documentation on the wiki, but the most up to date way will always be to examine existing examples of something similar to what you want to do.

## Exploit Foundation

HMS hasn't excluded any parts of Foundation (yet), so the full capability of Foundation Sites 6 is available if required.