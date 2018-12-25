# Settings


## get
Returns the value of a mod setting.

Don't call this method for table settings very frequently, because tables are cloned on every call.

**Parameters**

+ `option_name` _[string]_
+ `value` _[*]_ Value to store. Must be SJSON serializable.

## set

