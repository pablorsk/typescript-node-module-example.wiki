```javascript
// things.ts
export module Things {
    export interface IParams {
        size: Number;
        another_param?: Number;
    }
}
export module Things {
    export class Box implements IParams {
        public size: number = 5;
    }
}

// app.ts
import { Things } from 'things';
let mybox = new Things.Box();
console.log('mybox size:',  mybox.size);
```