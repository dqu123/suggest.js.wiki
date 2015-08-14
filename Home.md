Welcome to the suggest.js wiki!

<h2>Dictionary format</h2>
```javascript 
// Simple dictionary
{'word': 'definition', ...} 
// Simple dictionary with arrays
{'word': ['def1', 'def2'], ...} 
// Complex/Translation dictionary
{'word': {'value': 'translated text', 
                         'help_text': 'definition text'},  ...  }   
// Complex dictionary with arrays 
{'word': [ {'value': 'text',  'help_text': 'text'},
           {'value': 'text', 'help_text': 'text'} ],  ... } 
```