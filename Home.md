The * character is considered as a start/end of an italic text even inside of a code block.
 - This is a line with a *(star) character in the middle and an inline code block with another one star character: `this one: *`. Works fine with a space before a star.
 - Does not work that fine when there is no space. Look: *yfgeurgy `asdf*`.
 - Checking if a star can start an italic text from inside of a code block: `this is a code *block`. This is not a code block*. Nope, seems OK.
 - Checking if a start inside of a code block still works if there is another one after the block: *this should be an italic text `this is code*` this supposed to be an italic as well* .