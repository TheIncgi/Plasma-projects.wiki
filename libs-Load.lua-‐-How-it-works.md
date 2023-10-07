**This page is in progress**
# Index
 1. Async
 2. Parts of the code
 3. Tokenize source code
 4. Label tokens
 5. Build instructions 
 6. Gathering expressions
 7. Extended postfix
 8. Execute

# 1. Async
## Some background
Plasma's `Lua Program` node calls the `loop()` function once every tick, failing to finish running code in a timely manner means the game can lag or freeze. To avoid this we need a system that lets us stop what we're doing and continue in the next tick.\
Ordinarily this would be a great job for `coroutines`, but sadly they're not available in that environment, so we'll have to use something else.

## A queue of callbacks
In a nutshell, all the `Async` library is about is just managing a queue of tasks.\
That's it.\
\
There's a couple of details like being able to insert multiple tasks in sequence to a queue,\
some helpers for loops, but not much more to it (ignoring multiple threads for now).\
The syntax of it all however is a mess... **but don't worry, there's pictures and animations ahead and you can ignore this part if you need to.**\
\
Here's an example of how the code is transformed:
```lua
function foo( tokens )
  --init
  local things = 0
  --loop
  for i, token in ipairs( tokens ) do
    if isThing( token ) then
      things = thinks + evaluate(token)
    end
  end
  --after loop
  return things / 10
end
```
This for loop could take up a significant amount of time if there's thousands of tokens, so it seems like a good candidate to make asynchronous.\
We'll also pretend that `evaluate` is also async now to show how return values are captured..\
So it becomes this monstrosity...
```lua
function foo( tokens )
  --init can stay the same
  local things = 0
  Async.insertTasks(
    Async.forEach("loop",             --(debugLabel, consumer, pairs/ipairs, table)
      function( i, token )
        if isThing( token ) then
          Async.insertTask(
            {
               label = "call evaluate",
               func = function()
                 evaluate( token )
               end
            },{
               label = "get result of evaluate",
               func = function( result )
                 things = things + result
               end
            }
          )      
        end --if
      end, 
      ipairs, --itterator
      tokens  --table
    ),
    {
      label = "return",
      func = function()
        return {things} --wrapped in table means they are return values
      end
    }
  )
end
```
...yup...\
\
Anyway, here's a visualization of how some of this plays out:\
[Animation](https://github.com/TheIncgi/Plasma-projects/assets/30257460/afb35f9e-1442-460b-9398-1050679440ca)\
**^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^**
(Video won't embed in markdown :( )


## About the return values
`true` a task is complete and can be removed from the queue, no return values\
`{1,2,3}` task is complete, and is returning values to be unpacked\
`false` task is not done and must be called again (typically loops)\

# 2. Parts of the code
![code_parts](https://github.com/TheIncgi/Plasma-projects/assets/30257460/8557c8cc-667b-4828-bf33-0941c5d017cc)

Tokens -> small chunk of text (seen in next section), operators, keywords, variables, etc...\
Keywords [blue] -> control flow of the program\
Evaluation [orange] -> call, math, expressions, conditions, initializations, etc...\
`=` is treated as flow control because `=` is not a valid operator in an expression in Lua (but is in other languages).\
The left side also needs some evaluation in some cases, like:
```lua
x[5+6] = 100
```
so it's may require some evaluation.\
The name of the function is highlighted green because it's info about the function, but isn't an instruction and doesn't need evaluation (..unless it's in a table, but you get the idea)

# 3. Tokenization
This step makes the initial source code significantly easier to work with, it basically amount to just splitting up your text into words and operators.\
Here's a basic example:
```lua
if x==10 then
  print("ok")
end
```
Tokenized:
`if`, `x`, `==`, `10`, `then`, `\n`, `print` `(`, `"ok"`, `)`, `\n`, `end`\
### Basic algorithm used
![Tokenizer drawio (1)](https://github.com/TheIncgi/Plasma-projects/assets/30257460/c26b1ece-486c-41d1-8f1d-eefefc8f367d)

Determining if something is a valid token is as simple as asking: *if this text **is** a token, what kind would it be?*
The types I check for are:
| Type | Description |
|:-----|:------------|
| comment | Entire chunk of text we can ignore |
| incomplete comment | Block comment that hasn't been closed. Like an unfinished string, we need to find the end of it |
| string | A completed string with it's opening and closing quotes/brackets included in the token |
| unfinished string | A string that's been opened, but not closed yet |
| new line | `\n` Hold on to this to track line numbers later |
| variable | could be valid as a variable name, we'll worry about if it's a keyword later |
| op       | any chunk of symbols that makes sense `==`, `+`, `~=`, `...` etc |
| number   | Integer (`1234`), Decimal(`7.5`), Hex (`0x12AB`), Binary (`0b0101`) |

## The Tokenizer Implementation
[Chunk typing](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L534-L586)\
[Patterns](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L447-L457)\
[Operator list](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L459-L518) (ignore the numbers for now, we'll get back to that)\
[Tokenizer](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L608-L655)\


# 4. Token classification
This step could probably be smooshed into step `1.`, but I chose to keep it separate just to help keep the tokenizer neat and avoids having to make
complicated changes to it.\
\
In this step tokens get wrapped into a table with some extra info about them, and potentially merged into one.\
We'll also count up the `\n` and block level as we go so we can put them in the wrapped tokens. This will help with debugging and instruction building later.\
\
Some important steps to do here:
1. count new lines
2. parse numbers (int, hex, float, binary)
3. apply string escapes
4. group multiple assignments (ex: `a,b = 1,2` groups `a,b`)
5. convert `true`, `false`, `nil` into the correct values
6. determine if a operator is unary form of it (ex: `-10 + 3` `-` is unary/negate, `10 - 3` `-` isn't)
7. count keywords to determine block level
\
4. It might be easier to do somewhere else like in the instruction building step, but this is where I have it. There's a bit of extra work created when\
initializing a table, at this point I wouldn't revise it though since things are working. \
\
A typical token being wrapped:\
Unwrapped: `0x15`\
Wrapped:
```lua
local infoToken = {
  value = 21,
  type = "number",
  line = 15,
  blockLevel = 2
}
```
All tokens get wrapped up for the sake of consistency. Later when `function` tokens get made they may have different contents if the underlying function
is a native function or one that we've built. All tokens will have the `type` value at minimum.

## Implementation
[`tokenCleanup` aka classification](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L657-L948)
1. [Count lines](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L668C5-L672)
2. [Parse numbers](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L708-L726)
3. [Apply string escapes](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L899-L915)
4. [Group assignment variables](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L736-L849)
5. [Convert true/false/nil](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L728-L734)
6. [Unary operator `-`](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L719C10-L726)
   [Unary operator `~`](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L694-L706)
7. [Track block level](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L871-L886)

# 5. Build instructions
This step is about analyzing keywords and determining where evaluation segment begin.\
It boils down to reading the next unprocessed token, if it's a keyword like `while` for example, then read the next expression as infix (just the normal order). Since `while` creates a new local scope we'll add an instruction to add a new scope along with our `while` instruction and also add this instruction to stack of blocks that need to know how to loop or skip. When we get to `end` we can update the `while` from the stack (pop it off) so it knows it can skip to that instruction. Finally it will also need an instruction to close the scope.\
\
**Why not just make the `while` instruction double as a `create scope` instruction?**\
for instructions like `for`-`do` `end` we'll want to keep a scope to track our iterating variable(s), when we jump to an instruction, we can have the bit that makes a new scope outside the part that updates or checks our variables giving us a bit more control without any extra headaches.\
\
[implementation](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L1257-L1613)

# 6. Gathering expressions
Expressions could be anything after an `=`, something between `if` and `then` or even just a lone line of `callFoo()`.\
From the previous step we'll get the starting point of an expression, and here we'll report the end of it so the instruction builder can continue after it. We can do this by checking if the next token can be used to continue the expression.\
If we had (starting instruction: `x =`) `x + 1 callFoo()` we know that it will split up like `x + 1` and `callFoo()` since there isn't an operator between `1` and `callFoo`.\
\
Some of the trouble comes in when you something like a table declaration with a function in it. Suddenly you need to be back to building instructions!\
When you get the resulting list of instructions for that function, you can go back to building your table and collecting the rest of the expression.\
\
The main loop of [this function](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L1025-L1163) basically checks *was the last token an operator?* then *can this token go at the end of the current expression?*\
If it runs out of tokens, that's probably just the end of the program unless you've ended on something weird like a `+`

# 7. Extended postfix
This assumes you already have at least an understanding of how to do an evaluation in `postfix` and some rough idea of how to do infix to postfix.
If not check out YouTube for some explainer videos, animations may also be helpful.\
\
There's a couple of special additions to your classic postfix example, namely calls and short circuiting with `and` and `or`.\

## Short circuiting
This is the thing that lets you avoid calculating the rest of an expression when it isn't needed.\
For reference:
```lua
x = false and foo()
y = true or foo()
```
This is the thing that stops `foo()` from being called in either example.\
To see how this is implemented we can look at this diagram:
![Infix-Postfix short circuiting-Page-2 drawio (1)](https://github.com/TheIncgi/Plasma-projects/assets/30257460/619e81a1-cfc8-4ba3-a7a6-3c490dee38da)
When the postfix expression is built, we insert a flag as soon as we encounter `and` or `or` and stick it into our output, we also put the actual `and` or `or` value into our operator stack with a low priority so it should end up near the end of the expression. When everything has finally been popped out of the operator stack we're left with postfix as seen in the diagram.\
\
To evaluate, we start off like normal.\
When we encounter a `🚩` we look at future instructions until:
 - we find `🚩`, this means that there's some () and we ended up with a nested expression
 - we find `and`/`or`, check if it's the one that matched up with our `🚩`
Once we find our matching operator, (`or` in this case) we can check if the left side (top of stack) is *truthy*.
Depending on that we can either keep the left side or discard it and continue with execution after the `🚩`.\
We might also decide to skip to the index after our matching `and`/`or` operator depending on which we have.\
\
In my implementation I chose to simply count how many flags vs `and`/`or` I encountered to see if I'm in a nested expression, you could also choose to tag them in advance to skip directly over for an optimization.\
\
Calls are setup in a somewhat similar manner with a call `🚩` to mark where args start (this is a different flag than the one for and/or),\
and a call operator, which in my case I've kept the token value in it so I can check if we're calling with `{}` or `()`.\
The point of the flag is to make it easy to identify which elements on the stack are meant to be part of the function call, and which is the function.

## Without varargs
Consider this example (without varargs for now, `,` could simply mean to leave the value on the stack and continue with an expression):
```lua
function bar() end
function foo(x, y) end
foo(bar, 3)
```
This would make a postfix expression like:\
`foo`,`bar`,`3`,`( call`\
When you get to the call, it's unclear if the call is meant to call `bar` with `3` as the arg or `foo` with `bar`,`3` as the arg.\
`foo`,`🚩`,`bar`,`3`,`( call`\
With the flag it's easy to spot.\

## With Varargs
For languages using varargs, `,` will append values together. For this I make a new wrapped value like:
```
--given x, x
--x
{ type="number", value = 10 }
--varargs
{
  type = "varargs",
  value = x.value,
  values = {x, x}
}
```
Doing it this way just makes it easy to always be able to do `.value` for the first value of the varargs for places we want to treat it like a regular value.\
Our above example ends up with postfix like this instead:\
`foo`,`bar`,`3`,`,`,`( call`\
..which makes `bar` and `3` turn into a vararg, now there's only one value to pass into the function, cool.\
But what about calls with no args?\
\
...Well...\
We could do one of the following:
 - look for `()` pairs when doing postfix and mark it as a no args call
 - use the flag system (I stuck with this)

maybe some other options too, but this works well enough for me.

# 8. Execute
If you've made it this far you're most of the way there at this point. To execute you start with a set of instructions from the `build instructions` step. Check for which **keyword** the instruction is about, and evaluate and move the instruction index around as needed. You'll also need a system to keep track of variables in the current scope and a way to check for upvalues (from a parent scope). When dealing with loops and `if`/`elseif`/`else` instructions I'd stick something into my scope object (not accessible from the executed code) to track things like *did the if else at this block level run one of it's blocks?* so I could easily check if the `else` or `elseif` parts just needed to move the instruction pointer forward to the `end` block
