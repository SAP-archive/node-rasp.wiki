The prototypes of string and buffer objects implement a set of functions in order to access the underlying taint information.

**String.prototype.taint([_String tag_])**
* Returns a tainted copy of the string given an optional tag to be stored along with the taint.

``` JavaScript
const x = 'foo';
const y = x.taint();
x.getTaint(); 
> [ ]
y.getTaint();
> [ { begin: 0, end: 3, flow: [ [Object] ] } ]
```

**String.prototype.isTainted()**

* Returns a boolean value indicating if any part of the string is tainted or not.

``` JavaScript
const x = 'foo'.taint();
x.isTainted();
> true
```

**String.prototype.getTaint()**
* Returns the taint information of a given string as an array of taint ranges.

``` JavaScript
const x = 'foo'.taint();
x.getTaint();
> [ { begin: 0, end: 3, flow: [ [Object] ] } ]
```

**String.prototype.untaint()**
* Returns a copy of a given string without any taint information attached.

``` JavaScript
const x = 'foo'.taint();
const y = x.untaint();
x.getTaint();
> [ { begin: 0, end: 3, flow: [ [Object] ] } ]
y.getTaint();
> [ ]
```

**process.taintVersion()**
* Returns the version of the current taint implementation.

``` JavaScript
process.taintVersion()
> "v0.2.0"
```