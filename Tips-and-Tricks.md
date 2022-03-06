## Calling SMILER within a Python script

If you'd like to call the smiler executable from a python script, you could do something like:

```
import subprocess

command = ["/path/to/your/smiler/executable", "run", "-e", "your_experiment.yaml"]
rc = subprocess.call(command)
```
You can do this with any smiler command. The rc value will be 0 on success, >0 on failure.