Below is a table of the special symbols and conventions vroom recognizes. See the files under `examples/` and in particular `examples/basics.vroom` for explanations.

<!-- Note for editors: the code spans below use NO-BREAK SPACE characters to render literal spaces -->
| Symbol  | Description     | Action          | Example                          | Controls              |
| ------- | --------------- | --------------- | -------------------------------- | --------------------- |
|         | unindented line | comment         | `This is a comment`              |                       |
| `  > `  | gt leader       | input           | `  > iHello, world!<ESC>`        | `(N.Ns)` (delay)      |
| `  :`   | colon leader    | command         | `  :echomsg 'A message'`         | `(N.Ns)` (delay)      |
| `  % `  | percent leader  | text            | `  % Insert this into buffer`    | `(N.Ns)` (delay)      |
| `  `    | 2-space indent  | output (buffer) | `  This text must be in buffer`  | `(N)` (buffer number) |
| `  &`   | ampersand       | empty output    | `  &`                            |                       |
| `  ~ `  | tilde leader    | message         | `  ~ Echo'd!`                    | |
| `  |`   | pipe leader     | continuation    | `  |…TO A BIGGER HOUSE!`         | |
| `  @`   | at leader       | directive       | `  @clear`                       | varies                |
TODO: Finish this table.