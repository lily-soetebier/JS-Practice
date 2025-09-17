# Describe Me - A Lesson on Data Types

![Cute bunch of 4 kittens](./../assets/images/cute-kittens.jpg)

Let's pause for a second and make sure that we understand how data are another way to describe our reality. Different types of data and data structures offer us different ways to carry out this descriptive work.

In small groups of 3-4 people, work through the following sections that ask you to describe the above image of kittens with different types of data primitives and data structures.

<p class="warning">
  Be sure to render your variables to the page in a separate codeblock, so you know the code is working.
</p>

## 1. String

Create a variable that is assigned a String that describes this image in 1-2 sentences.

```js
let photoDesc = "Eight blue eyes stare at me."
```
```js
photoDesc
```

## 2. Array

Create a variable that is assigned to an Array that has 4 or more values to describe this image.

```js
let kittenNames = ["Spoon", "Spatula", "Fork", "Knife",]
```
```js
kittenNames
```
## 3. Object

Create a variable that is assigned 1 object with at least 4 key-value pairs.
```js
let spoonCat = {
  name: "Spoon",
  eyeColor: "blue",
  furColor: "grey tabby",
  positionLTR: 0,
}
```
```js
spoonCat
```

## 4. Array of Objects

Create a variable that is assigned an Array with 4 objects that represent each kitten. Make sure that each kitten object shares the same keys.

```js
let kittens =[ 
  {
    name: "Spoon",
    eyeColor: "blue",
    furColor: "grey tabby",
    positionLTR: 0,
  },
  {
    name: "Spatula",
    eyeColor: "blue",
    furColor: "orange tabby",
    positionLTR: 1,
  },
  {
    name: "Fork",
    eyeColor: "blue",
    furColor: "grey tabby",
    positionLTR: 2,
  },
  {
    name: "Knife",
    eyeColor: "blue",
    furColor: "grey tabby",
    positionLTR: 3,
  },
  
]
```
```js
kittens
```

## Helpful Transformative Methods in JS

We should remember a few useful methods, when working with the above types of data. Let's practice some of them together:

### Strings
```js
photoDesc
```
```js
```

### Arrays
```js
kittenNames.map(
  //accessor function
  (name) => {
    console.log(name)
    return "name: " + name
  }
)
//assumes that there will always be a returned value for each initial item; this means that if there is a conditional and something doesn't meet the condition, it will return undefined in that spot rather than leaving it blank (which a for loop would do)

// maps will help you to manipulate items in the array

```
```js
kittenNames
```

### Objects

```js
/**
 * Objects:
 * Accessing values with keys; Adding new properties (key-value pairs)
**/
let keyColor = "furColor"

```
```js
spoonCat[keyColor]
```
### Array of Objects
```js
```
