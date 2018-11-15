These are the code style guidelines that should be followed when contributing to Zim.

Indentation
-----------

Indent = two spaces

Not hard tabs. Not four spaces. Not however many spaces you feel like.

2 spaces.

When using line continuations, indent with 2 extra spaces:

```
for x in a very very very very \
    very very very long line; do
  print ${x}
done
```

Line length
-----------

Be reasonable. Keeping within 80 characters is recommended, 120 is the maximum.

Variables
---------

Limit the scope of variables to `local` if within a function.

Wrap your variables in `${curly} ${braces}`.

Use `${snake_case}` for your variables. 
**NOT** `${camelCase}` or `${FuCk_you_iDoWhat_i_want}`.

Use existing variables whenever possible:
* Good: `${PWD}` `${USER}`
* Bad: `$(pwd)` `$(whoami)`

Flow logic
----------

For short single commands, prefer one-liners:
* `for` with the Zsh syntax: `for x (foo bar) print ${x}`
* `&&` instead of if: `[[ -d ${dir} ]] && cd ${dir}`

Otherwise just place `; do` `; then` on the same line as `while`, `for ... in`, and `if`.

Use `(( ))` for arithmetic conditions, and `[[ ]]` for other condition evaluations. Don't use `[ ]`.

With arithmetic conditions:
* Don't use `$` in front of variables: `(( var > 1 ))`  
* Unless some substitution is needed: `(( ${#var} > 1 ))`

Functions
---------

Use POSIX syntax:
```
foo() {
  print 'bar'
}
```

NOTE: There *is* a difference between this and ksh style, but unless you know what it is and you're **sure** you need it, use POSIX.

Misc
----

Do **NOT** use backticks ``` ` ``` to execute something in a subshell. This GRINDS MY GEARS.
`$(print "use parentheses")`
