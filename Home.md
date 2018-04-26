Welcome to the volt-compiler wiki! This will serve as a collaborative notebook throughout the development process to explain, breakdown, and revise concepts and logic used throughout the compiler. Read through to learn more about the structure and logic used at each stage.

## tokenizer
* **lexical analysis** portion of the compiler
* converts raw code into **tokens** using **tokenizer** (or lexer)
* the **tokens** object is an array of tiny little objects that describe isolated pieces of the volt syntax
    * numbers, labels, punctuation, operators, etc.

The current token types as examples are as follows:
```javascript
[
	{ type: 'word', value: 'use'	},
	{ type: 'number', value: '5'	},
	{ type: 'string', value: 'hi'	},
	{ type: 'brace', value: '{'	},
	{ type: 'paren', value: '('	},
	{ type: 'colon', value: ':'	},
	{ type: 'semi', value: ';'	},
	{ type: 'cond', value: '=='	},
]
```

## parser
[in progress]

## transformer
[in progress]

## code generator
[in progress]