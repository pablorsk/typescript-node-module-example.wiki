```javascript
// things.ts
export module Things {
    export class Box {
        public size: number = 5;
    }
}

// app.ts
import { Things } from 'things';
let mybox = new Things.Box();
console.log('mybox size:',  mybox.size);
```