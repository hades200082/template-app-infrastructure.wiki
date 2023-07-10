# Front end solution architecture

The front end solution is a Next JS 13 application, but there are a few things to know about the folder structure.

## Source code

All source code relating to the application should be located somewhere in the `~/src` directory.

### `~/src/app`

The Next JS 13 application is configured to use the `app` router. This directory contains the layouts, routes and pages based on the Next JS 13 app router pattern.

### `~/src/components`

The `components` directory contains any components that are shared across multiple pages/layouts, as well as all general/generic components (such as form controls).

### `~/src/hooks`

The `hooks` directory is where any custom react hooks should go.

### `~/src/lib`

The `lib` directory is the place to put "library" modules. For example, the typed access to environment variables, or simple exports of fixed JSON or arrays of hard-coded data, options objects, etc.

### `~/src/services`

The `services` directory is the place to put any modules that provide data access services, or larger modules that perform business/application logic.

### `~/src/stories`

The `stories` directory holds any StoryBook stories relating to our custom components.

### `~/src/types`

The `types` directory is the place for any custom `*.d.ts*` TypeScript type definition files that need to be created or imported manually.

### `~/src/utils`

The `utils` directory is the place for small modules that perform simple "quality of life" tasks, such as parsing a URL from a string into a consistent format, or validating something with a regex.