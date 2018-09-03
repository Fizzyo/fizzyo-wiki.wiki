## Fizzyo backend uses the "new" JavaScript

A lot of developers have previous experience writing JavaScript for browsers. `Fizzyo-backend` is completely different - it's running JavaScript as a backend platform, using [Node.js](https://nodejs.org/en/).

Moreover, most developers are used to writing in an older flavour of JavaScript called EcmaScript 5, or **ES5** for short. `Fizzyo-backend`, on the other hand, uses EcmaScript 6, or **ES6**. Take a look at the comparison below, where the same function called `greetings` is written in both ES5 and ES6.
```javascript
// ES5 syntax --> Bad
function greetings (name) {
 return 'hello ' + name
}
```
```javascript
// ES6 syntax --> Good
const greetings = (name) => {
 return `hello ${name}`;
}
```

As you can see, these code snippets look almost nothing alike, and that's because ES6 brings a lot of new features that make code much cleaner and more expressive. For general knowledge, I suggest you skim [this article](https://codeburst.io/es6-tutorial-for-beginners-5f3c4e7960be).

The more ES6 coding experience you can get, the better, so make sure to Google around and learn as much as you can. When in doubt, you can always look through the existing `Fizzyo-backend` code base and find some examples, or consult Tim Kuzhagaliyev.

## Common mistakes