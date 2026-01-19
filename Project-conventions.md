# Front-end
## Linter
The linter is a tool in the front-end SvelteKit project that checks your code for mistakes and ensures it follows the team’s style rules. It’s set up in eslint.config.js and runs with the commands npm run lint (just check) or npm run lint:fix (automatically fix simple issues).
It helps catch common problems, like unused variables, leftover debugger statements, or inconsistent quotes, and also gives gentle warnings for things like TODO comments. For .svelte files, it checks Svelte-specific things to make sure the app behaves correctly.

The linter for this project is set up in the front-end SvelteKit project using the file `eslint.config.js`. It uses the official Svelte ESLint configuration as a base and adds some project-specific rules.

You can run the linter with the commands defined in `package.json`:
- `npm run lint` → checks your code for any issues or style violations.  
- `npm run lint:fix` → automatically fixes problems that can be corrected.

The rules we follow include:
- Warn if console statements are used, except for `console.error`, `console.warn`, and `console.info`.  
- Disallow `debugger` statements.  
- Enforce consistent quotes in code.  
- Prefer `const` over `let` or `var` when possible.  

```javascript
import svelte from '@sveltejs/eslint-config';

/*
  ESLint configuration for a SvelteKit project.
  Uses the official Svelte ESLint config as a base and extends it with project-specific rules.
*/
export default [
  // Spread in the official Svelte ESLint config.
  // This includes recommended rules for .svelte files, TypeScript, and general best practices.
  ...svelte,

  // ---------------------------------------------------
  // Ignore generated and dependency files
  // ---------------------------------------------------
  {
    ignores: [
      '.svelte-kit/', // SvelteKit build folder
      'build/',       // Vite build folder
      'dist/',        // Distribution folder (optional)
      'node_modules/' // External dependencies
    ]
  },

  // ---------------------------------------------------
  // Global rule overrides for all JS/TS files
  // ---------------------------------------------------
  {
    rules: {
      // Warn on console statements, except these three allowed methods
      // - console.error: for actual errors
      // - console.warn: for warnings
      // - console.info: for informational messages
      'no-console': ['warn', { allow: ['error', 'warn', 'info'] }],

      // Error on debugger statements
      'no-debugger': 'error',

      // Enforce consistent quotes (single or double depending on @stylistic/quotes config)
      '@stylistic/quotes': 'warn',

      // Prefer const over let/var where possible
      'prefer-const': 'error',

      // Disallow unused variables in TypeScript files
      '@typescript-eslint/no-unused-vars': 'error',

      // Warn when comments contain TODO or FIXME
      // Helps catch unfinished code or reminders before shipping
      'no-warning-comments': [
        'warn',
        { terms: ['todo', 'fixme'] }
      ]
    }
  },

  // ---------------------------------------------------
  // Svelte-specific rules for .svelte files only
  // ---------------------------------------------------
  {
    files: ['**/*.svelte'],
    rules: {
      // Disable requiring `key` on each block
      'svelte/require-each-key': 'off',

      // Warn when using `goto()` without resolve() in hooks or load functions
      // Ensures proper SvelteKit navigation handling
      'svelte/no-navigation-without-resolve': 'warn',
    }
  }
];
```