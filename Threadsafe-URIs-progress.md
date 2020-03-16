# Setters in IDL

### Tracking bug: [OMT-nsIURI](https://bugzilla.mozilla.org/show_bug.cgi?id=922464)

## nsIURI setters  [~~bug 1433958~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1433958)  [~~bug 1434163~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1434163)

- [x] nsIURI.spec [~~bug 1431204~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1431204)
- [x] nsIURI.scheme
- [x] nsIURI.userPass
- [x] nsIURI.username
- [x] nsIURI.password
- [x] nsIURI.hostPort
- [x] nsIURI.setHostAndPort() > we can remove this method
- [x] nsIURI.host
- [x] nsIURI.port
- [x] nsIURI.pathQueryRef
- [x] nsIURI.ref
- [x] nsIURI.filePath
- [x] nsIURI.query
- [x] nsIURI.setQueryWithEncoding

## nsIURL setters [~~bug 1432519~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432519) [~~bug 1432320~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432320)

- [x] nsIURL.directory
- [x] nsIURL.fileName
- [x] nsIURL.fileBaseName
- [x] nsIURL.fileExtension

## nsIFileURL setters [~~bug 1432602~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432602) [~~bug 1434766~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1434766)

- [x] nsIFileURL.file

## nsIStandardURL setters [~~bug 1432187~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432187)

- [x] nsIStandardURL.init
- [x] nsIStandardURL.setDefaultPort()

## nsIMutable setters

- [ ] nsIMutable.mutable

## nsISerializable setters

- [x] nsISerializable.read [almost-done](https://searchfox.org/mozilla-central/rev/b7e3ec2468d42fa59d86c03ec7afeb209813f1d4/netwerk/base/nsIURIMutator.idl#100)

## nsIIPCSerializableURI setters [~~bug 1441688~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1441688)

- [x] nsIIPCSerializableURI.deserialize [almost-done](https://searchfox.org/mozilla-central/rev/b7e3ec2468d42fa59d86c03ec7afeb209813f1d4/netwerk/base/nsIURIMutator.idl#94)

## nsIJARURI setters [~~bug 1432613~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432613)

- [x] nsIJARURI.JAREntry

## nsIMozIconURI setters [~~bug 1432620~~](https://bugzilla.mozilla.org/show_bug.cgi?id=1432620)

- [x] nsIMozIconURI.iconURL
- [x] nsIMozIconURI.imageSize
- [x] nsIMozIconURI.contentType

## nsIWeakReference setters [bug 1416791](https://bugzilla.mozilla.org/show_bug.cgi?id=1416791)

- [x] nsIWeakReference - not thread safe!! [bug 1416791](https://bugzilla.mozilla.org/show_bug.cgi?id=1416791)

## Other issues
- [x] Get rid of internal mutability
- [x] Mark implementations NS_DECL_THREADSAFE_ISUPPORTS
- [x] Remove linkedList from nsStandardURL (or make thread safe)
- [x] Make constructors private [bug 1442242](https://bugzilla.mozilla.org/show_bug.cgi?id=1442242)
- [ ] Ensure that mutator.finalize() returns error when it has an empty URI
- [x] Followup - remove unnecessary clone() calls - immutable, so no clones necessary. (1448330, 1476928)


# Classes implementing nsIURI

- nsStandardURL [nsStandardURL.h](https://searchfox.org/mozilla-central/source/netwerk/base/nsStandardURL.h)
  - SubstitutingURL [SubstitutingProtocolHandler.h](https://searchfox.org/mozilla-central/source/netwerk/protocol/res/SubstitutingProtocolHandler.h)
    - SubstitutingJARURL [SubstitutingJARURI.h](https://searchfox.org/mozilla-central/source/netwerk/protocol/res/SubstitutingJARURI.h#26)
- nsSimpleURI [nsSimpleURI](https://searchfox.org/mozilla-central/source/netwerk/base/nsSimpleURI.h)
  - nsSimpleNestedURI [nsSimpleNestedURI.h](https://searchfox.org/mozilla-central/source/netwerk/base/nsSimpleNestedURI.h)
    - nsNestedAboutURI [nsAboutProtocolHandler.h](https://searchfox.org/mozilla-central/source/netwerk/protocol/about/nsAboutProtocolHandler.h)
  - nsHostObjectURI [nsHostObjectURI](https://searchfox.org/mozilla-central/source/dom/file/nsHostObjectURI.h)
  - nsJSURI [nsJSProtocolHandler.h](https://searchfox.org/mozilla-central/source/dom/jsurl/nsJSProtocolHandler.h)
- nsJARURI [nsJARURI.h](https://searchfox.org/mozilla-central/source/modules/libjar/nsJARURI.h)
- NullPrincipalURI [NullPrincipalURI.h](https://searchfox.org/mozilla-central/source/caps/NullPrincipalURI.h)
- nsMozIconURI [nsIconURI.h](https://searchfox.org/mozilla-central/source/image/decoders/icon/nsIconURI.h)

# Interfaces implemented by nsIURI objects

### nsStandardURL
* `nsIFileURL -> nsIURL -> nsIURI -> nsISupports`
* `nsIStandardURL -> nsIMutable -> nsISupports`
* `nsISerializable -> nsISupports`
* `nsIClassInfo -> nsISupports`
* `nsISizeOf -> nsISupports`
* `nsIIPCSerializableURI -> nsISupports`
* `nsISensitiveInfoHiddenURI -> nsISupports`

### nsSimpleURI
* `nsIURI -> nsISupports`
* `nsISerializable -> nsISupports`
* `nsIClassInfo -> nsISupports`
* `nsIMutable -> nsISupports`
* `nsISizeOf -> nsISupports`
* `nsIIPCSerializableURI -> nsISupports`

### nsSimpleNestedURI: (extends nsSimpleURI)
* `nsINestedURI -> nsISupports`

### nsNestedAboutURI: (extends nsSimpleNestedURI)

### SubstitutingURL: (extends nsStandardURL)

### nsJARURI
* `nsIJARURI -> nsIURL -> nsIURI -> nsISupports`
* `nsISerializale -> nsISupports`
* `nsIClassInfo -> nsISupports`
* `nsINestedURI -> nsISupports`
* `nsIIPCSerializableURI -> nsISupports`

### NullPrincipalURI
* `nsIURI -> nsISupports`
* `nsISizeOf -> nsISupports`
* `nsIIPCSerializableURI -> nsISupports`

### nsMozIconURI
* `nsIMozIconURI -> nsIURI -> nsISupports`
* `nsIIPCSerializableURI -> nsISupports`
* `nsINestedURI -> nsISupports`

### nsHostObjectURI: (extends nsSimpleURI)
* `nsIURIWithPrincipal -> nsISupports`
* `nsIURIWithBlobImpl -> nsISupports`
* `nsSupportsWeakReference -> nsISupportsWeakReference -> nsISupports (!!)`
* `void ForgetBlobImpl() (!!)`

# Protocol handler implementations:

`nsIProtocolHandler`
  `GenericProtocolHandler [deleted 1420622]`
  `FeedProtocolHandler [deleted 1420622]`
  `PodCastProtocolHandler [deleted 1420622]`
  `nsChromeProtocolHandler`
  `ProtocolHandler (test_no_remote_registration.js)`
  `nsHostObjectProtocolHandler`
    `nsFontTableProtocolHandler`
    `nsBlobProtocolHandler`
  `nsJSProtocolHandler`
  `nsIconProtocolHandler`
  `nsJARProtocolHandler`
  `nsAboutProtocolHandler`
  `nsDataHandler`
  `nsFileProtocolHandler`
  `nsGIOProtocolHandler`
  `nsHttpHandler`
  `ExtensionProtocolHandler`
  `SubstitutingProtocolHandler`
  `nsResProtocolHandler`
  `nsViewSourceHandler`
  `BaseWebSocketChannel`
  `WebSocketChannelChild`
  `nsWyciwygProtocolHandler`
  `CustomProtocolHandler (browser_nsIFormPOSTActionChannel.js)`
  `ProtocolHandler (test_1351443-missing-NewChannel2.js)`
  `ProtocolHandler (test_bug894586.js)`
  `TestProtocolHandler (test_protocolproxyservice.js)`
  `PageIconProtocolHandler`
  `mozProtocolHandler`
  `nsHostObjectProtocolHandler`
  `nsAnnoProtocolHandler`
  `PageThumbsProtocol`
  `nsExternalProtocolHandler`
  `nsAndroidProtocolHandler`

# Protocol handler interfaces

`nsIProtocolHandlerWithDynamicFlags`
`nsISubstitutingProtocolHandler`
`nsIJARProtocolHandler`
`nsIExternalProtocolHandler`
`nsIProxiedProtocolHandler`
`nsIHttpProtocolHandler`
