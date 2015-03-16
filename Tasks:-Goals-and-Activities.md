| Goal          | achieved by
|:--------------|:--
| block found   | find block
| block nearby  | walk to block, place block
| item found    | find item, mine block
| item stored   | pick up item, craft item, smelt item
| item equipped | equip item

| Activity                  | pre-conditions              | post
|:--------------------------|:----------------------------|:--
| find block                |                             | block found
| walk to block             | block found                 | block nearby
| place block               | item equipped               | block nearby
| mine block                | item equipped, block nearby | item found
| find item                 |                             | item found
| pick up item              | item found                  | item stored
| craft/enchant/repair item | block nearby, item stored   | item stored
| smelt/brew item           | block nearby, item stored   | item stored
| equip item                | item stored                 | item equipped

| Activity                  | duration   | execution
|:--------------------------|:-----------|:---------
| place block               | constant   | instant
| equip item                | constant   | instant\*
| walk to block             | constant   | instant\*
| enchant item              | constant   | instant\*
| repair item               | constant   | instant\*
| craft item                | constant   | instant\*
|                           |            |
| find item                 | constant   | parallel
| smelt/brew item           | known time | parallel
| find block                | background | parallel
|                           |            |
| pick up item from ground  | known time | blocking
| mine block                | known time | blocking  

\* *multiple packets*