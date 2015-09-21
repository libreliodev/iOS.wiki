### Building the app for testing
In order to test, you can use the Wind target.

### Building a customized app
#### 1- Preparing the customizations assets
Customize the app by following the instructions at https://github.com/libreliodev/iOS/wiki/Customization

#### 2- Building the customized app
There are 3 possible methods for building a customized app

##### Using the wind target
You can use your own target, and replace the existing elements in this target by the customized ones.

##### Using the script target
In order to use the script target:
- duplicate the `Wind` folder (on the root level of this repo) and put the duplicated folder anywhere you want on your hard drive
- create (or edit) a `path.txt`file in the `ScriptTarget`folder, and put the path to your folder in this file, for example `/Users/xxx/myapp`
- build the app after selecting the `script` target 
