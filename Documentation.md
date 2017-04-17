# KeyGen Library – KeyGen Documentation

*Updated for KeyGen Library v1.0.1*

### Parameters

Parameter | | Type | Default
-|-|-|-
`$length` | The keygen length | integer | 12
`$numeric` | Allow numeric characters? | boolean | ✔ *true*
`$lowercase` | Allow lowercase characters? | boolean | ✔ *true*
`$uppercase` | Allow uppercase characters? | boolean | ✔ *true*
`$special` | Allow special characters? | boolean | ❌ *false*
`$redundancy` | Reuse already used characters? | boolean | ✔ *true*

### Characters Sets

- `NUMERIC` = `"1234567890"`  
- `LOWERCASE` = `"abcdefghijklmnopqrstuvwxyz"`  
- `UPPERCASE` = `"ABCDEFGHIJKLMNOPQRSTUVWXYZ"`  
- `SPECIAL` = `"!#$%&\()+-;?@[]^_{||}"`

---

### Functions

- **keygen() function**: `keygen( $length, $numeric, $lowercase, $uppercase, $special, $redundancy )`  
*All the parameters are optional.*  
Returns the keygen if no error occurred, false otherwise.  
e.g. `keygen(12, true, true, true, false, false)` => `"IEdK2pgzwkQu"`  
e.g. `keygen(0)` => `false`

- **getErrorInfos() function**: `getErrorInfos()`  
Returns the error if an error occurred last time `keygen()` was called, false otherwise.  
e.g. => `Array ("id" => 1, "code" => "ERR_UNKNOWN", "message" => "An unknown error occurred." )`

- **getParams() function**: `getParams()`  
Returns the current parameters.  
e.g. => `Array ("length" => "12", "numeric" => true, "lowercase" => true, "uppercase" => true, "special" => false, "redundancy" => false )`

- **resetParams() function**: `resetParams()`  
Reset the parameters to their default values.