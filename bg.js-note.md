## [question bg_js_01] how can i get API KEY for weather app?
## [question bg_js_02] what happend i use querySelector with 2 selectors?
## [question bg_js_03] what is the fetch?
## [question bg_js_04] what is the units=metric?
## [question bg_js_05] what is the .then?
## [question bg_js_06] what is the =>?
### [Arrow Functions](https://www.w3schools.com/js/js_es6.asp)
- Arrow functions allows a short syntax for writing function expressions.
- You don't need the function keyword, the return keyword, and the curly brackets.
> Example

`// ES5
var x = function(x, y) {
   return x * y;
}`

`// ES6
const x = (x, y) => x * y;`
## [question bg_js_07] what is the JSON.parse()?
### [JSON.parse()](https://www.w3schools.com/js/js_json_parse.asp)
- A common use of JSON is to exchange data to/from a web server.
- When receiving data from a web server, the data is always a string.
- Parse the data with JSON.parse(), and the data becomes a JavaScript object.
## [question bg_js_08] what is the JSON.stringify()?
### [JSON.stringify()](https://www.w3schools.com/js/js_json_stringify.asp)
- A common use of JSON is to exchange data to/from a web server.
- When sending data to a web server, the data has to be a string.
- Convert a JavaScript object into a string with JSON.stringify().

> input
`{ name: "John", age: 30, city: "New York" }`

> output
`{"name":"John","age":30,"city":"New York"}`

[Example](https://www.w3schools.com/js/tryit.asp?filename=tryjson_stringify)
## [question bg_js_09] what is the navigator.geolocation.getCurrentPosition?

### [navigator](https://www.w3schools.com/jsref/obj_navigator.asp)
- The navigator object contains information about the browser.

### [navigator.geolocation](https://www.w3schools.com/jsref/prop_nav_geolocation.asp)
- The geolocation property returns a Geolocation object that can be used to locate the user's position

### [navigator.geolocation.getCurrentPosition(Geolocation object)](https://www.w3schools.com/jsref/obj_geolocation.asp)
- Returns the current position of the device

