Consistant coding standards should be used throughout all of the source code.
These standarde were taken from the 2016 code.

## Java

All source code files should be [UTF-8](https://en.m.wikipedia.org/wiki/UTF-8) encoded and use a single newline character for linebreaks (`'\n'` or `0x0a`).

### Naming

Use normal Java naming standards:

*  `methodName` and `variableName` - Camel Case
*  `ClassName` - Capital Camel Case
*  `CONSTANT_NAME` - Capital with Underscores

### Indentation and Brackets

The opening brace should always be on the **next** line.

Use a single tab for indentation.
Each tab should have a width of 4 characters.
To help with this you can show whitespace in Eclipse with `Window > Preferences > General > Editors > Text Editors > Show whitespace characters`.

```
if(x.isX(), y)
{
	doSomething();
}
```

### Comments

```
// Inline comment

/*
 * Block
 * comment
 */

/**
 * Javadoc
 * comment
 */
```

Do not use the javadoc `@author` tag, use git log and git blame to see history.

## Git

### Commit Messages

Commits should be a short message describing changes.

Commits start with a capital letter, use imperative mood and don't end with a period.

Good:

*  `Add drive train subsystem`
*  `Fix LIDAR bug`

Bad:

*  `drive straight might work now?`
*  `did something`
*  `nothing much`
*  `not sure what I'm committing`

(All of these are from 2016)

### Commiting

#### Don'ts
Don't commit any binary class files.

Don't push merge conflicts.

Don't rewrite history or force push after merging into main repo.

#### Do's
Submit merge requests early and often, large merges cause merge conflicts.

Document your code.

All text files should be UTF-8 encoded and use a single newline character for linebreaks (`'\n'` or `0x0a`).

### gitignore

Every project should have a `.gitignore` file.

[Reference gitignore](https://github.com/dominikWin/frc-wiki/blob/master/res/.gitignore)