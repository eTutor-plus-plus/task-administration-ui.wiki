The Task-Administration UI is developed with [Angular](https://angular.dev/) and [PrimeNG](https://primeng.org) components. [Monaco Editor](https://microsoft.github.io/monaco-editor/) is used for inputs of code.

The UI communicates with the Task-Administration Server. In production environment the UI will be served by the Task-Administration Server.

The UI supports two languages: English and German. We use [Transloco](https://jsverse.github.io/transloco/) for internationalization. See the Transloco-Documentation for details. The translation files are stored in the `src/i18n` directory.

## Extending the UI

For information of how to extend the Task-Administration UI with a new task type, see [this wiki page](https://github.com/eTutor-plus-plus/task-administration-ui/wiki/New-Task-(Group)-Type). For information of how to add a custom language to the Monaco Editor, see the Monaco Documentation and `src/app/monaco` for examples.