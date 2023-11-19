Supreme Commander: Forged Alliance comes equipped with a Lua interpreter. Unlike compiled languages, where compilers can optimize and eliminate common inefficiencies, an interpreter executes code exactly as it is written. This makes 'code hygiene' particularly crucial. Your code navigates through its execution without the luxury of compiler optimizations. This article introduces various considerations to help write high performing code.

For references and additional reading:

- (1) [Lua 5.0 references](https://www.lua.org/ftp/refman-5.0.pdf)
- (2) [Lua 5.0 implementation](https://www.lua.org/doc/jucs05.pdf) (chapters 4, 5 and 7 are most relevant)
- (3) [Lua 5.0 performance tips](https://www.lua.org/gems/sample.pdf)

Specifically (2) and (3) are a good read that can help your understanding of this article.

### Scope of a value