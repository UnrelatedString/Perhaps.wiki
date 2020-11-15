# WIP

Some obvious structures to work with:

- forks (maybe generalize, probably not)
- nilad-dyad/dyad-nilad pairs (or should I say, (0,1)(2,x)/(2,x)(0,1) pairs?)
- ...just normal chaining I guess. Wouldn't be a terrible idea to abstract *everything* down to ultimately being a bunch of monads one after the other. Still haven't a clue about going forward with multi-returns but that might be either a good or terrible way to manage them

Nilad-dyad/dyad-nilad pairs should probably fuse before most "quicks" are applied, but I'm not sure how much else it would make sense to accord that level of priority to.

Maybe default constraints to pass their argument(s) through, but parse more complicated structures in a way that treats them differently? How to constrain right argument naturally?

Nilads between monads... implicit equality constraint, or just replace left argument? (Nilad after monad at the end of a line should definitely be an equality constraint)

Kind of want "quicks"/"operators"/"adverbs"/whatever to precede what they modify, but the more I think about that with left to right evaluation the more that seems like a terrible idea. If prefix, apply to whole rest of line if at end, if suffix, apply to whole rest of line if at beginning. Having some doubts about giving in to my aesthetic sensibilities and allowing some to take a left and right argument, rather than both to the same side, but perhaps if they take a left and right argument, both behaviors could be admitted!