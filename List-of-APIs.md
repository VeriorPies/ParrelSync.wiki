### ClonesManager.IsClone()
Will return true if this is a cloned project, else false.  
Here's an example usage:  
```
// This should be editor only
#if UNITY_EDITOR
using UnityEngine;
using ParrelSync;

public class MyMultiplayerTestScript: MonoBehaviour
{
    void Start()
    {
        if (ClonesManager.IsClone()) 
        {
          // This is a clone project, connect to local host
        }
        else  
        { 
          // This is the original project, start server
        }
    }
}
#endif
```

### ClonesManager.GetArgument()
Will return the custom argument of the cloned project.  
Check out the [[Argument]] page for more details.
