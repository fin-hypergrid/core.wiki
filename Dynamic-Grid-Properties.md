## `grid.addProperties `
Is a method of your instance of [Hypergrid](http://openfin.github.io/fin-hypergrid/doc/Hypergrid.html))

It accesses the properties described [here](http://openfin.github.io/fin-hypergrid/doc/module-defaults.html), the majority of which are related to its rendering.

Here's an example that renders the grids without vertical gridlines but with horizontal gridlines

```html
 <!doctype html>
 <html>
 <head>
     <meta http-equiv="Content-Type" content="text/html;charset=utf-8" >
 </head>
 <body>
     <div id="fin-grid"></div>
 
     <script src="https://openfin.github.io/fin-hypergrid/build/fin-hypergrid.js"></script>
     <script>
         var grid = new fin.Hypergrid('#fin-grid', {
             data: [
                 { 'symbol':'APPL', 'name':'Apple Inc.', 'prevclose':'93.13' },
                 { 'symbol':'MSFT', 'name':'Microsoft Corporation', 'prevclose':'51.91' },
                 { 'symbol':'TSLA', 'name':'Tesla Motors Inc.', 'prevclose':'196.40' },
                 { 'symbol':'IBM', 'name':'International Business Machines Corp', 'prevclose':'155.35' }
             ]
         });

         grid.addProperties({gridLinesH: true, gridLinesV: false});
          
     </script>
 </body>
 </html>
```
