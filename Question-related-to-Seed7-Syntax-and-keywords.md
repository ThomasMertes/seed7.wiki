# Questions related to Seed7 keywords
 [Ref: Syntax Highlighting](https://thomasmertes.github.io/Seed7Home/faq.htm#add_syntax_highlighting)
- The keyword `inout` appears in two lists: **(answer: I have fixed this)** How? 
   - Keywords which are used in statements. 
   - Keywords which introduce declarations.

  Is `inout` really used in the 2 different contexts?  If so can you identify a context for the first of the 2 cases?

- The `catch` keyword is not listed in any group.  Should it? **(answer: `catch` can be in the middle of a `block` statement)**

- What are the `IN` and `OUT` in the [main proc of adup.sd7](https://github.com/ThomasMertes/seed7/blob/master/prg/addup.sd7#L122)?  Are they keywords? **(answer: They are not keywords but variables)**. I thought all variables needed to be declared, and they are not declared locally in main; are they global variables?

- Is `raise` a keyword?  `catch` is mentioned but not `raise`. **(answer: I added `raise` as keyword which introduces a statement)**

- Is `NIL` a constant?  It is used in s7c.sd7.  It's also missing in the keyword list. **(answer: `NIL` is a constant. I added it to the list of constants)**

- Is `$ message` a pragma or something to tell the compiler to emit a message.  Are there other such controls? **(answer: A `$` is used to introduce syntax- and system-declarations as well as pragmas)**

- I assume there are predefined exceptions, such as `RANGE_ERROR`.  Are there others?  Are these defined C pre-processor 'constants' defined in common.h?  Also, there are 10 values but more symbols, so several have the value 9.  How can the code distinguish between them? **(answer: I created a list of exceptions in [Syntax Highlighting](https://thomasmertes.github.io/Seed7Home/faq.htm#add_syntax_highlighting). That several exception macros use the value 9 is because of documentation in the code)**


