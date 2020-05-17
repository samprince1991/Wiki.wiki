1. Function to log time taken to execute a function 
```
const tick = Date.now();
const log = (v) => console.log(`${v} \n Elapsed: ${Date.now() - tick}ms`);
```
2. Timeout function which returns promise
```
  function timeout(ms) {
        return new Promise(resolve => setTimeout(resolve, ms));
      }
      await timeout(5000);
```
3. Object to JSON
```
JSON.stringify(obj);
```