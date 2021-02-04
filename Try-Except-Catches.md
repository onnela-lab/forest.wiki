## Advice Regarding Try-Except Logic
In general, when contributing code to forest that utilizes exceptions, try to avoid using bare except clauses unless the desired outcome is to truly catch all possible exceptions within the try clauses and prevent them from execution. This guidance should be especially followed when attempting to log instances where an execution resulted in a well-defined error. 

For instance, below is an example of an exception usage that should be avoid:
```
# Don't do this
try:
    # Do a whole bunch of stuff
except:
    # Log that something went wrong
```


