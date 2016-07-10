# Problem
Reverse a given String

# Approach

## Method 1 : Using Built-in Functions
1. Take the string and convert it into array using split('') function(Because Strings are immutable)
2. reverse the array using reverse()
3. Join the array using join('') and assign this value to revstr or return it.

## Method 2 : Using for loop
1. Loop through the string in reverse order.
2. Add each character to empty revstr and return it.

### What is immutable ? 
let's say
```javascript
var str = "chakri";
//Now try to change a character in string
str[2] = "z";
//It won't happen if you print str to console
console.log(str); // prints chakri
//You can do one thing
str+= "z";
console.log(str) // prints chakriz
```

# **Spoiler alert Scroll down to see solution**

```javascript
//Method 1
function reverseString(str) {
  var revstr = str.split('').reverse().join('');
  return revstr
}

//Method 2
revstr2 = ""
function reverseString2(str) {
  for(var i = str.length - 1; i >=0; i--){
    revstr2 += str[i];
  }
  return revstr2
}

console.log(reverseString("hello"));
console.log(reverseString2("chakri"));
````