# WIP

Parsing stages:

1. dyad-nilad/nilad-dyad binding
2. operator swap ("cursedfix")
3. left to right pattern match

Operators, being internally postfix, could operate on a stack of functions as they're sort of implied to in Jelly, or they could participate in pattern-matching directly.

Operator swap might need to be aware of arity, or it could insert a special token to be handled the same way as other missing arguments in the same stage when attempting to swap off the end of the program. Should multiple missing arguments consume other lines? What to do if no other lines--cycle around, use defaults, copy one in particular? I'm sort of thinking that maybe I'd want some operators to be worthwhile as *entire programs* unto themselves, which would mean defaults, but that would be functionality that can't be practically accessed in other situations--it would be the equivalent of hardcoding the empty program to print Hello, World. That's actually not a terrible idea... having exceptional functionality for an empty *line* could effectively make that a two-byte builtin, and in a sense it's a waste of that space to assign it to the identity function.

Chain pattern matching probably ought to just follow Jelly's example, after accounting for dyad-nilad binding. Where unbound nilads exist, they could split the chain--if a monadic chain encounters an unbound nilad, that nilad becomes the initial value of and left argument to a new dyadic chain the right argument of which is the value of the monadic chain; if a dyadic chain encounters an unbound nilad that nilad becomes the initial value of a new dyadic chain the right argument to which is the original dyadic chain's right argument and the left argument to which is the value of the original dyadic chain. If a line ends with an unbound nilad... implicit equality check? Ignore entirely? Perhaps if multiple unbound nilads occur in sequence within a line, the same behavior could be triggered, so maybe it could set the right argument? Plenty of options...

...also maybe binding should also occur as part of pattern-matching, for the sake of working nicely with operators in some respects, even though the swap should respect pairs... but if swap respects pairs, then it would be impossible to bind a dyad derived from an operator on a dyad! (unless the case in which the operator lies between the dyad and the nilad is special-cased to do that, rather than the other way around...)

Alternatively, binding can occur on a stack alongside operator parsing. This might save a lot of effort.

...what even is the point of binding again? Could just not count nilads when taking operator arguments--would also account for stuff like Jelly's `¡`, although that in particular might be better off taking the repetition count as a function argument... sometimes? I really need to think more about triads... `/` might be a better example, even though I'm not entirely sure I'd want windowed reduce, but at the same time I can't think of anything better to do with a nilad argument.

Wait, no, binding is still a good idea for operators that take multiple arguments

<s>Screw it operators swap the other way and are evaluated as prefix because unary operators being prefix would just be wrong. Imagine reducing by addition with `/+`. No. I also don't really want to make unary operators exempt from the swap, and in terms of readability having a clusterfuck of operators on the left would inform things better than on the right.</s> Staying postfix, and unary operators just *swap again* so they look postfix, because prefix ruins apparent precedence. Has the very pleasant internal consequence of padding both ends with placeholder tokens. Swap exemption would of course make it impossible to propagate a placeholder to the argument of a unary operator.

So, the real stages:

1. tokenize
2. split trains
3. operator swap
4. operators + binding
5. left to right pattern match and evaluate