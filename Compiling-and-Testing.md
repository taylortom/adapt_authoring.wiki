## Building the application

Depending on what you're working on, you may need to rebuild certain parts of the application before your changes take effect. 

### Front-end

As a general rule, anything you modify in the `frontend/src` folder will require a rebuild of some kind; to keep the front-end code as lightweight as possible, we run it through a few different optimisation and minification procedures.

Depending on the type of file, the required process will differ:

| Type | File extension | Command |
| ---- | -------------- | ------- |
| JavaScript | `.js` | `grunt build` |
| LESS/CSS | `.less`, `.css` | `grunt less` |
| Handlebars | `.hbs` | `grunt handlebars` |

**If in doubt**: do a `grunt build`

#### grunt watch

If you're spending a lot of time in the Handlebars or CSS/LESS, you may want to consider using `grunt watch`, which listens for any changes in those files, and runs the relevant build tasks `automatically`.

### Backend

Unlike the front-end, we don't optimise the server-side code. *However*, we have set up a few code-quality grunt tasks to scan your code for any errors and check for conformity to our project [code standards](https://github.com/adaptlearning/documentation/blob/master/01_cross_workstream/style_guide.md):

| Name | Description | Command |
| ---- | -------------- | ------- |
| JSCS | Checks your JavaScript code for style and formatting issues (in accordance with the project's code style guide). | `grunt jscs` |
| JS Hint | Helps to detect errors and potential problems in your JavaScript code. | `grunt jshint`<br/> *Optional: build specific parts of the application with*<br>`grunt jshint:frontend` and `grunt jshint:backend`|

## Testing

### TODO