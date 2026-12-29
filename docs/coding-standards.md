# Kexxer Coding Standards

Parent document: [Kexxer README](../README.md).

These recommendations cover choices that remain after formatting. Use the
repository's Prettier configuration and follow any project-specific conventions.

## JavaScript

### Braces and Blank Lines

- Use braces for every branch and loop, even for a single statement. Keep
  connected clauses such as `} else {` together.
- Separate a block from adjacent statements at the same indentation level with
  one blank line. Apply the same rule to variable declarations that span
  multiple lines after formatting.
- Adjacent blocks or multiline declarations share one blank line. Leave no blank
  line just inside the enclosing braces.
- Avoid manual alignment and `prettier-ignore` comments for layout. If similar
  functions wrap differently, try naming intermediate values in both.

### Modules and Objects

- When an ES module defines one named object, give the file stem, object, and
  named export the same name. For example, `PageSize.js` exports `PageSize`.
- Put the exported object immediately after imports. Put supporting functions
  below it in alphabetical order. Use function declarations so the object can
  call them during initialization.
- Use method shorthand for object methods, including async methods. When
  delegating to a shared function, call it inside the method body.
- Sort methods alphabetically by full name, including getters and setters.

### Arguments and Return Values

- Give parameters the suffix `Argument`. Reserve the shorter name for the
  converted or validated value.
- Put compound conditions in an `if` statement. When a result has a natural
  default, initialize it once and update it only when the conditions hold.
- Prefer a descriptive local variable and a single final `return` when
  practical. Use `const` for a single assignment. When updating an outer `let`
  variable, avoid redeclaring it inside a branch.
- Separate conversion, validation, and the final assignment or return with blank
  lines.

### Function Documentation

Use JSDoc to describe accepted inputs, conversions, return values, and any
exceptions callers need to handle. Match each `@param` name to the signature.
Explain what happens when an input is missing or invalid.

For example, this module accepts a page size from a URL query string. It keeps
the default when the requested size falls outside the supported range.

```js
export const PageSize = {
  /**
   * Chooses how many items to display per page.
   *
   * @param {string|null} sizeArgument The query value, or null if absent.
   * @returns {number} The value converted to a number if it is an integer
   *   from 1 through 100, or 20 otherwise.
   */
  parse(sizeArgument) {
    const size = Number(sizeArgument);
    let pageSize = 20;

    if (Number.isInteger(size) && size >= 1 && size <= 100) {
      pageSize = size;
    }

    return pageSize;
  },
};
```
