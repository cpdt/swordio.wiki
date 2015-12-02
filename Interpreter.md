The 'official' Swordio interpreter is written in Javascript, allowing it to run both in the command line (with [NodeJS](https://nodejs.org/) or similar), and in the browser (with [Browserify](http://browserify.org/) et al).

## Command-line Usage

### Installation

In order to run Swordio over the command-line, you need to install Swordio globally from [NPM](https://www.npmjs.com/), after you've installed [Node](https://nodejs.org/).

```bash
npm install swordio -g
```

### Commands

Installing Swordio globally provides one command, `swordio`, that can be used to run your code. The usage for this command is detailed below:

```text
  Usage: swordio [file] [-i <text>] [--input <text>] [-s] [--stdin] [-c <code>] [--code <code>]
                 [-o <file>] [--output <file>] [--help] [--version]

Runs Swordio code. Use [file] or --input to provide the map. Outputs any program result to
--output or stdout.

  Options:
      file
          An input Swordio file.

      -i <text>, --input <text>
          Uses the provided text as input to the Swordio program.

      -s, --stdin
          Use stdin as input to the Swordio program.

      -c <code>, --code <code>
          Uses the provided code instead of the file.

      -o <file>, --output <file>
          Writes the program output to a file instead of stdout.

      --help
          Shows this help message.

      --version
          Displays the version number of the Swordio interpreter.
```

## Javascript Usage

### Installation

Swordio is provided as a Node package. This can be installed locally for a Node project with the following command: (note that a `package.json` file must be present in the current directory, which can be created with the command `npm init`)

```bash
npm install swordio --save
```

### Example

The `swordio` package contains various classes and objects that are useful for advanced usage, as well as a few functions for simple execution. Below is a simple example showing how to run code read from a file. For more information, see the [[Library Documentation]].

```js
var swordio = require('swordio');
var fs = require('fs');

var code = fs.readFile(process.argv[3], 'utf8');
console.log("Output is:");
console.log(swordio.run(code, process.argv[4]));
```