I (Hoaq) had some old TODO list before I stopped working on this project. I picked out the items that I understand and added them to the issue tracker. However several items remain, which I can no longer figure out. Here they are:

* tu dó păi súq hóa bi dủasūe jí cu nîqdāo hi po/ dó ka — do should not be unbound, since it didn't hop over an outer-scope binding
* tao? tu shi/ paiV suq/ hoa/ na hi do/ moq — hi not moved to top-scope. it's because do instead of rai
* mo? «hu mi/ Hoaq?» teo prints two closing quotes — strip trailing space off quoted discourse
* move lambda-quantifiers to front of their block
* ta do/
* ta hoa/
* hi do/
* hi hoa/
* de? li^ lu? mai? ja do/ hoa/ => de({{λY λX mai(X, Y)}()}), but Y should be bound in the outer lambda.
   * then **ja do/ raiV** is really **ja do/ lu/ mea? hoa/ do/**
   * consequence, a lambda and non-lambda can always be distinguished by whether the top-most Statement node is a lambda binding.
   * li always opens a lambda scope — forces a lambda binding even if one but explicitly given
   * non-lu content also opens a lambda scope, but doesn't force at least one lambda binding
   * ja do/
   * ja hoa/
* fix all lu/li/ma/tio cases
   * remove **lo** for now? or is **lo** like **lu**, but without creating **hoa** (i.e., a content clause as a predicate... i.e., same as ma, but with = instead of mane predicate)?
   * ma? (λx x=?{...}) or (λx mane(x, {...})) or (λx x=[...]) — https://en.m.wikipedia.org/wiki/Iverson_bracket
   * ma^ same as above
   * ma/ [ιx : mane(x, {...})], works out of the box, given above
   * ma~ from above too
   * maV same as above
   * ma\ from above too
   * lu?
   * lu^ should this use =? i don't think so actually. i think it should just be a predicate {...}(x)
   * lu/
   * luV
   * lu~
   * lu\
   * li?
   * li^
   * li/
   * liV
   * li~
   * li\
   * tio? all of tio should be just like the corresponding ma
   * tio^
   * tio/
   * tio~
   * tioV
   * tio\
* don't rewrite binops in interp, just when printing
* add github bug for ru/serial precedence change
* simplify [∃x : tuq({λy P(y)})] => [Λx : P(x)]
* Unit tests
* use numerals for numbers
* pódō => pó dó