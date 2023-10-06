**This page is in progress**
# Index
 0a. Async\
 0b. Parts of the code\
 1. Tokenize source code
 2. Label tokens
 3. Build instructions 
 4. Generate postfix
 5. Execute

# 0a. Async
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
Anyway, here's a visualization of how this plays out:\
[Animation in progress]

## About the return values
`true` a task is complete and can be removed from the queue, no return values\
`{1,2,3}` task is complete, and is returning values to be unpacked\
`false` task is not done and must be called again (typically loops)\

# 0b. Parts of the code
**TODO diagram**
Tokens -> small chunk of text, operators, keywords, variables, etc...
Keywords -> control flow of the program
Evaluation -> call, math, expressions

# 1. Tokenization
This step makes the initial source code significantly easier to work with, it basically amount to just splitting up your text into words and operators.\
Here's a basic example:
Source:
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


# 2. Token classification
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

**TODO** wrapped token examples as table

## Implementation
[`tokenCleanup` aka classification](https://github.com/TheIncgi/Plasma-projects/blob/374a5b8b45f462353798b6f986d6f3e0e30f2c2b/libs/Load.lua#L657-L948)
**TODO** links to each sub-step

# 3. Build instructions
This step is about analyzing keywords and determining where evaluation segment begin.