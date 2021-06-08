Modules are a Javascript file which is `require`'d by the main application. (How Real Javascript Modules are)  
A good place to learn is by studying the default module files included with the bot.
# File Location
Create a new `<moduleName>.js` file in the `modules\` directory
# File Structure
The Module Files are real module files so if you are ever stuck [Read the Documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), but for now you can just create a file containing the following base.
```
module.exports = {
    name: 'Example',
    description: 'An example module',
    commands: [
    ],
};
```