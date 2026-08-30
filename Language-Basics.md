# Language Basics

All programs begin with `**FREE` to indicate free-format RPG IV:

```rpgle
**FREE

// Declarations go here
DCL-S name VARCHAR(50);

// Executable statements
name = 'World';
DSPLY 'Hello, ' + %TRIM(name) + '!';

*INLR = *ON;
RETURN;
```

### Comments

```rpgle
// Single-line comment
```

### Statement Terminator

Statements end with a semicolon (`;`).
