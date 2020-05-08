# Clockwork
Clockwork is a client-side validation utilities library. 
It can be used natively or as part of any javascript framework, and offers __25+__ validation rules out of out the box.  

## Installation
Pull it via npm
```
npm i @primitivesocial/clockwork --save
```

## Usage
```js
import {is_string, min} from "primitivesocial/clockwork";

let name = 'primitive';
if(is_string(name) && min(name, 3))
    window.alert(name + ' is valid');
```

## Available Rules
- `after` Validates if a given date is after another date