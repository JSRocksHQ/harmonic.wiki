Harmonic templates are based on the awesome [Nunjucks](http://mozilla.github.io/nunjucks/).  
Basically, if you want to create an Harmonic template, you can use all Nunjucks features.  

## How to create an Harmonic template

### Basics
Create a directory inside the `/src/templates` folder.  
This folder must to have the html template files (for now, just `index.html` and `post.html`), and a folder named `resources`.  
Inside this folder you can add all static files you want. Every file and folder will be copied to the public folder when you run `harmonic build`.  

### Config
You can extend the config object in your template.  
Just create a `config.json` file in the root directory of your template.  
This data will be bound to the existing config object and you can't get the values.


### Includes
You can split your files in partials.  
Put all reusable code inside a folder named `partials` or any name you want.  
In your templates you can just include the partials like this:  
```
{% include "partials/footer.html" %}
```
