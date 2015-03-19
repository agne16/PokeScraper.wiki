## Bracket Style 
* When creating a new scope, opening and closing curly brackets should be on their own line. For example:

```JavaScript
for(var i = 0; i < info.data.byteLength; i++) 
{
    datum +=String.fromCharCode(dv.getInt8(i));
}
```

or

```CSS
p.local_device 
{
    color: gray;
    cursor: default;
}
```

* An exception can be made when configuring a Google Chart that consists of multiple series with "one-liner" options.
```JavaScript
series:
{
    0  : { color: '#A8A77A'}, //Normal
    1  : { color: '#EE8130'}, //Fire
    2  : { color: '#6390F0'}, //Water
    3  : { color: '#F7D02C'}, //Electric
    4  : { color: '#7AC74C'}, //Grass
    5  : { color: '#96D9D6'}, //Ice
    6  : { color: '#C22E28'}, //Fighting
    7  : { color: '#A33EA1'}, //Poison
    8  : { color: '#E2BF65'}, //Ground
    9  : { color: '#A98FF3'}, //Flying
    10 : { color: '#F95587'}, //Psychic
    11 : { color: '#A6B91A'}, //Bug
    12 : { color: '#B6A136'}, //Rock
    13 : { color: '#735797'}, //Ghost
    14 : { color: '#6F35FC'}, //Dragon
    15 : { color: '#705746'}, //Dark
    16 : { color: '#B7B7CE'}, //Steel
    17 : { color: '#D685AD'}, //Fairy
},
```