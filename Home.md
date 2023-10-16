# Python Datastructures- List

Like a string, a list is a sequence of values. In a string, the values are characters; in a list, they can be any type. The values in a list are called elements or sometimes items.

1. Creating an empty list:
 `**numbers = []**`

2.Print List objects
 `>>cheeses = ['Cheddar', 'Edam', 'Gouda']`
 `>>numbers = [42,123]`
 `>>empty = []`
 `>>print(cheeses,numbers,empty)`
 `['Cheddar','Edam','Gouda'][42,123][]`

3. Lists are mutable unlike Strings
` print(cheeses[0]) -> 'Cheddar'`
 `numbers = [42,123]`
`numbers[1]=5`
`print(numbers) -> [42,5]`

4. List Indices
List indices work the same way as string indices:
• Any integer expression can be used as an index.
• If you try to read or write an element that does not exist, you get an IndexError.
• If an index has a negative value, it counts backward from the end of the list.

5.Traversing a List
* for loop- this works well if you only need to read the elements of the list.
` for cheese in cheeses:`
  `print(cheese)`

*  if you want to write or update the elements, you need the indices. A common way to do that is to combine the
built-in functions range and len:
`for i in range[len(numbers)]`
 `numbers[i] = numbers[i]*2`
. **len** returns the number of elements in the list. **range** returns a list of indices from **0 to n − 1**, where n is the length of the list

A for loop over an empty list never runs the body:
`for x in []:`
`print('This never happens.')`

Although a list can contain another list, the nested list still counts as a single element. The
length of this list is four:
`['spam', 1, ['Brie', 'Roquefort', 'Pol le Veq'], [1, 2, 3]]`

A slice operator on the left side of an assignment can update multiple elements:
>>> t = ['a', 'b', 'c', 'd', 'e', 'f']
>>> t[1:3] = ['x', 'y']
>>> t
['a', 'x', 'y', 'd', 'e', 'f']
