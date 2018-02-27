## JS: Instantiate new SimpleURI and set spec and ref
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
  return Cc["@mozilla.org/network/simple-uri-mutator;1"] // note _mutator_ in the name
           .createInstance(Ci.nsIURIMutator)
           .setSpec(aSpec)
           .setRef("bla")
           .finalize()
}

```

## JS: change the ref on a URI
```javascript

function changeRef(aURI) {
  let uri = aURI.clone();
  uri.ref = "bla";
  return uri;
}

```

becomes 

```javascript


function changeRef(aURI) {
  return aURI.mutate()
             .setRef("bla")
             .finalize()
}

```


## C++: return new URI with different ref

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

## C++: instantiate new URI via explicit mutator class

```C++
nsresult OldWay(nsACString& aSpec, nsIURI** aNewURI) {
    nsCOMPtr<nsIURI> newURI = new nsStandardURL();
    nsresult rv = newURI->SetSpec(aSpec);
    NS_ENSURE_SUCCESS(rv, rv);
    newURI.forget(aNewURI);
    return NS_OK;
}
```

becomes
```C++
#include "nsIURIMutator.h"
nsresult EvenBetterWay(nsACString& aSpec, nsIURI** aNewURI) {
    return NS_MutateURI(new nsStandardURL::Mutator())
             .SetSpec(aSpec)
             .Finalize(aNewURI);
}
```


## C++: instantiate new URI via contract ID

```C++
nsresult OldWay(nsACString& aSpec, nsIURI** aNewURI) {
    nsCOMPtr<nsIStandardURL> stdURL(do_CreateInstance(NS_STANDARDURL_CONTRACTID));
    nsresult rv = stdURL->Init(nsIStandardURL::URLTYPE_NO_AUTHORITY, -1,
                               aSpec, nullptr, nullptr);
    NS_ENSURE_SUCCESS(rv, rv);
    stdURL.forget(aNewURI);
    return NS_OK;
}
```

becomes
```C++
#include "nsIURIMutator.h"
nsresult EvenBetterWay(nsACString& aSpec, nsIURI** aNewURI) {
    return NS_MutateURI(NS_STANDARDURLMUTATOR_CONTRACTID) /* note mutator in the name */
             .Apply(NS_MutatorMethod(&nsIStandardURLMutator::Init,
                                     nsIStandardURL::URLTYPE_NO_AUTHORITY, -1,
                                     aSpec, nullptr, nullptr,
                                     nullptr)) /* last arg is mutator. Usually null in C++ */
             .Finalize(aNewURI);
}
// Note: if you need to pass a refcounted object to NS_MutatorMethod it must be wrapped in RefPtr or nsCOMPtr

```

## JS: call init (or other methods) on a URI
```javascript

function init(aSpec) {
  let uri = Cc["@mozilla.org/network/standard-url;1"]
              .createInstance(Ci.nsIStandardURL);
  uri.init(Ci.nsIStandardURL.URLTYPE_AUTHORITY, 65535, aSpec, "UTF-8", null);
  return uri; // returns nsIStandardURL
}

```

becomes 

```javascript

function init(aSpec) {
  return Cc["@mozilla.org/network/standard-url-mutator;1"]
           .createInstance(Ci.nsIStandardURLMutator) // Or another interface implemented by this object
           .init(Ci.nsIStandardURL.URLTYPE_AUTHORITY, 65535, aSpec, "UTF-8", null) // returns nsIURIMutator
           .finalize()
           .QueryInterface(Ci.nsIStandardURL); // we want it to return nsIStandardURL
}

```