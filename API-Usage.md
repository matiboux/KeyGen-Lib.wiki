# Using the API

**The API is provided as a working example**, using the KeyGen PHP Library.  
The API gets its parameters from **GET** or **POST** methods (_POST has priority_), and the script returns a JSON response with — hopefully — the generated keygen.

## Input parameters

* "**numeric**" or "**num**" (_boolean_) (_default: true_)  
  – If true, the keygen could can contain numeric characters.
* "**lowercase**" or "**low**" (_boolean_) (_default: true_)  
  – If true, the keygen could can contain lowercase characters.
* "**uppercase**" or "**upp**" (_boolean_) (_default: true_)  
  – If true, the keygen could can contain uppercase characters.
* "**special**" or "**spe**" (_boolean_) (_default: false_)  
  – If true, the keygen could can contain special characters.
* "**length**" or "**len**" (_numeric_) (_default: 12_)  
  – Define the keygen length.
* "**redundancy**" or "**red**" (_boolean_) (_default: true_)  
  – If true, characters can appear multiple times in the keygen.

## JSON response items

* "**error**" (_boolean_)  
  – Indicate if there is an error. _If true, "error-infos" will be defined._
  * "**error-infos**" (_array_)  
    – Gives information about about the error.
* "**response**" (_string_)  
  – Contains the generated keygen (if nothing went wrong).
* "**parameters**" (_array_)  
  – A reminder of the parameters used when generating the keygen.
* "**default-parameters**" (_boolean_)  
  – If true, indicates the parameters were not changed by the user.
* "**forced-redundancy**" (_boolean_)  
  – If true, redundancy was set to false, but was forced to true in order to generate a keygen with the specified length.