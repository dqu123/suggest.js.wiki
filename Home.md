Welcome to the suggest.js wiki!

<h2>Dictionary format</h2>
```javascript 
{'word': 'definition', ...} // Simple dictionary
{'word': ['def1', 'def2'], ...}  // Simple dictionary with arrays
{'word': {'translation': 'translated text', 
                         'def': 'definition text'},  ...  }   // Complex/Translation dictionary
{'word': [ {'trans1': 'text',  'def1': 'text'},
           {'trans2': 'text', 'def2': 'text'} ],  ... } // Complex dictionary with arrays 
```