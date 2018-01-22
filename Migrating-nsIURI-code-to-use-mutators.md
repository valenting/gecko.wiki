## Simple JS example
```javascript

function newURI(aSpec) {
  let uri = Cc["@mozilla.org/network/simple-uri;1"].createInstance(Ci.nsIURI);
  uri.spec = aSpec;
  uri.ref = "bla";
  return uri;
}

```

becomes 

```javascript


function newURI(aSpec) {
  return Cc["@mozilla.org/network/simple-uri-mutator;1"]
           .createInstance(Ci.nsIURIMutator)
           .setSpec(aSpec)
           .setRef("bla")
           .finalize()
}

```

## Simple C++ example

```C++
nsresult OldWay(nsIURI* aURI, nsIURI** changedURI) {
    nsCOMPtr<nsIURI> newURI;
    nsresult rv = aURI->Clone(getter_AddRefs(newURI));
    NS_ENSURE_SUCCESS(rv, rv);
    rv = newURI->SetRef(NS_LITERAL_CSTRING("test"));
    newURI.forget(changedURI);
    return rv;
}
```

becomes
```C++
#include "nsIURIMutator.h"
nsresult EvenBetterWay(nsIURI* aURI, nsIURI** changedURI) {
    return NS_MutateURI(aURI)
             .SetRef(NS_LITERAL_CSTRING("test"));
             .Finalize(changedURI);
}
```