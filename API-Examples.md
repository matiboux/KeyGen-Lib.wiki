# API Examples

**To know more about input parameters**, visit the [API Usage](https://github.com/matiboux/KeyGen-Lib/wiki/API-Usage) wiki page.

* Using default parameters: **`api.php`**  
  ```
  {
    "error": false,
    "response": "2Bo9PGEU69RV",
    "parameters": {
      "length": 12,
      "numeric": true,
      "lowercase": true,
      "uppercase": true,
      "special": false,
      "redundancy": true
    },
    "default-parameters": true,
    "forced-redundancy": false,
    ...
  }
  ```

* Changing only the length: **`api.php?len=30`** or **`api.php?length=30`** 
  ```
  {
    "error": false,
    "response": "NVWZvarzYia7KETGyHHNYxA7kmLhi9",
    "parameters": {
      "length": "30",
      "numeric": true,
      "lowercase": true,
      "uppercase": true,
      "special": false,
      "redundancy": true
    },
    "default-parameters": false,
    "forced-redundancy": false,
    ...
  }
  ```

* Changing all the parameters: **`api.php?num=1&low=0&upp=0&spe=0&len=10&red=0`** or [...]  
  ```
  {
    "error": false,
    "response": "0147852963",
    "parameters": {
      "length": "10",
      "numeric": "1",
      "lowercase": "0",
      "uppercase": "0",
      "special": "0",
      "redundancy": "0"
    },
    "default-parameters": false,
    "forced-redundancy": false,
    ...
  }`

/!\ **Note**: Unlike what this last example may lead you to think, calling the API with these parameters **does not** work as a random number generator. It's a random sequence of characters picked from an only-numerical set of characters (0-9).