1. We use Allman style braces, where each brace begins on a new line. A single line statement block can go without braces but the block must be properly indented on its own line.
2. We use tabs for indentation.
3. We use `camelCase` properties and method names within classes.
4. We always specify the visibility. (i.e. `public function writeMe()` not `function writeMe()`).
5. Avoid more than one empty line at any time. For example, do not have two blank lines between members of a type.
6. Avoid extra and trailing free spaces. For example avoid `if(myVar == 0)...`, where the dots mark the excess free spaces.
7. If a file happens to differ in style from these guidelines, the existing style in that file will take precedence, until the entire file is refactored.
8. Class constants are named in `ALL_CAPS` with underscores separating words and should be located as the first declaration in class definitions.