 Module [jsonManager.js](https://github.com/apolope/workes-api/tree/main/src/jsonManager.js)

To use this class, three parameters are required

```js
const jsonManager = new JsonManager(path, file, enableLog);
```

- path
> Specifies the file path <br>
> Accept string <br>
> **ex: '/home/user\/'** <br>
> **ex: '/home/user'** <br>
> **ex: 'c:\user\\'** <br>
> **ex: 'c:\user'**

- file
> Specifies the file name <br>
> Accept string <br>
> **ex: 'file.txt'** <br>
> **ex: 'file.json'** <br>

- enableLog
> Specifies if the log is enabled <br>
> Accept string or boolean <br>
> **ex: true** <br>
> **ex: 'true'** <br>
> **ex: false** <br>
> **ex: 'false'** <br>

# How to use (example)
```js
const { JsonManager } = require("./jsonManager")

const jsonManager = new JsonManager(__dirname, 'test.txt', 'true')

var objectToUpdate = {
    firstName: "Apolonio",
    lastName: "Serafim"
}

const exec = async () => {
    let json = await jsonManager.getObject()
    console.log(json)
    // Read file and put value on var json as object
    // Output {firstName: "Apolonio",lastName: "Serafim"} (object)

    let jsonKeys = await jsonManager.getKeys()
    console.log(jsonKeys)
    // Read file and put value of keys on var jsonKeys as object array
    // Output ["firstName", "lastName"] (array of string)

    await jsonManager.updateFile(objectToUpdate)
    // Update object and auto save to disk
    // Output void

    await jsonManager.changeFile(__dirname, 'testOne.json', true)
    // Change object file and auto save and reinit object of class
    // Output void

    await jsonManager.testPrintValues()
    // Method only for print values for testing
    // Output
        // this.logCount
        // 16
        // this.fileUpdated
        // false
        // this.logEnabled
        // true
        // this.file
        // testOne.json
        // this.pathExists
        // true
        // this.path
        // /home/apolonio
        // this.fileWithPath
        // /home/apolonio/testOne.json
        // this.readingFile
        // false
        // this.json
        // { firstName: 'Apolonio', lastName: 'Serafim' }

exec()
```

# Methods
## To use
- async getObject()
- async getKeys()
- async updateFile(jsonObject)
- async changeFile(path, file, enableLog)
- async testPrintValues()

## Do not use
- isExistsPath(path)
> Assists the class to check path exists

- isExistsFile()
> Assists the class to check file in path exists

- async toInit(path, file, enableLog)
> Assists the class to object init or reinit in case of change file

- async readFile()
> Assists the class to read file in disk

- async saveFile(jsonStringfied)
> Assists the class to save file in disk

- fileIsRead()
> Assists the class to check if file is read

- async isNeedReadFile()
> Assists the class to check if file need to be read

- log(text, erroType)
> Assists the class to log or not actions