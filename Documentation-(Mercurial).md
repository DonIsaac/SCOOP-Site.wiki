The SCOOP site uses Architekt, a static-site generator written to compile handlebars into valid HTML.

External Documentation:
* [Handlebars](https://handlebars-draft.knappi.org/guide/) - Templating language that Architekt uses to generate html pages.

* [Handlebars-Layouts](https://github.com/shannonmoeller/handlebars-layouts) - Plugin for Handlebars that allows you to specify a base layout into which all other content will be placed.

* [Sassy CSS (sass)](https://sass-lang.com/documentation) - A better CSS that allows nested selectors, imports, functions, and other useful features. Docs give examples for SCSS and SASS; this project uses SCSS, which is the one that uses curly braces for blocks.


***

Description/Specification for template features (very similar to Handlebars documentation)
----------------------------------------------------------------------------
Context:
- During rendering, a Handlebars file may receive a JSON object containing the relevant data called the context. Any sub-fields of the object are accessible directly by name inside templates.
- For example: say we have an object called "foo" with two sub-fields "bar" and "baz". These fields have the entirely random values 4 and 20, respectively, such that foo['bar'] = 4 and foo['baz'] = 20. If foo is the context in a template, then we could access "bar" or "baz" by simply using their names where we want to put their values.
- Further, if "bar" has another sub-field called top, we can access that with bar.top when foo is our context.

Layouts:
- The "master" object of a page. You can use a layout to create a common container for views/partials across different pages.

Views:
- A template that represents a single page. These can contain partials or dynamic content, and are often placed in a view

Partials:
- Smaller templates than views that are intended to be reused in various places.

Helpers:
- Helpers allow you to implement functionality that isn't specifically part of Handlebars or HTML. These are generally functions that return a value to be displayed in the page where they were called.
- Simplest example of a helper is {{#if cond}} {{/if}}, which renders the content between the tags if cond evaluates to true.

