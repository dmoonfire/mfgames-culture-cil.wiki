There are a few components to the [ISO 639](http://en.wikipedia.org/wiki/ISO_639) code:

* A two character code (`en` and `fr`).
* A three character version (`eng`).

Actually, there are two versions, a bibliographic and a terminologic code. These are known as the `B` and `T` codes respectively. The bibliographic code is based on the English translation of the name while the terminologic is based on the language’s name for itself. For example, the bibliographic code for Armenian is `arm` while the terminologic is `hye`. According to Wikipedia, the terminologic is the preferred over the bibliographic.

Also, `en` and `eng` are two different codes for the same language and this library provides that equivalency.

# Implementation

The language codes are implemented as `MfGames.Culture.Codes.LanguageCode`. This is an immutable class which encapsulates the two-character and both three-character abbreviations in a matter that provides type-safety by having a specific class and equivalency while comparing language codes.

``` csharp
var english1 = new MfGames.Culture.Codes.LanguageCode("eng");
var english2 = new MfGames.Culture.Codes.LanguageCode("eng", "en");

Assert.AreEqual(english1, english2);
Assert.IsTrue(english1 == english2);
```

Each code has the various components of ISO 639 as available as properties. In addition, the `ToString()` method resolves to the preferred Alpha-3 code.

``` csharp
var armenian = new LanguageCode("hye", "hy", "arm");

Assert.AreEqual("hye", armenian.IsoAlpha3);
Assert.AreEqual("hye", armenian.IsoAlpha3T);
Assert.AreEqual("arm", armenian.IsoAlpha3B);
Assert.AreEqual("hy", armenian.IsoAlpha2);
Assert.AreEqual("hye", armenian.ToString());
```

# Manager

Because language codes have the potential of being reused in many items, some care is taken to help reduce the memory of this implementation. To do that, semi-singleton manager class `LanguageCodeManager` is used to provide a single instance of any given code.

``` csharp
var manager = LanguageCodeManager.Instance;
var english1 = manager.Get("eng");
var english2 = manager.Get("en");
var english3 = manager.GetIsoAlpha3("eng");
var english4 = manager.GetIsoAlpha3T("eng");

Assert.IsTrue(english1 == english2);
Assert.IsTrue(english1 == english3);
Assert.IsTrue(english1 == english4);
```

The property `LanguageCodeManager.Instance` is a static `ILanguageCodeManager` but the members are all instance properties. For unit testing or dependency injection, you can use the `ILanguageCodeManager` directly without ever accessing the static singleton. If you prefer the singleton, then you can use that.

```csharp
LanguageCodeManager.Instance = new LanguageCodeManager();
LanguageCodeManager.Instance.Add(new LanguageCode("xmi")); // Miwāfu
LanguageCodeManager.Instance.Add("xlo"); // Lorban

Assert.AreEqual(2, LanguageCodeManager.Instance.Count);
```

A new `LanguageCodeManager` does not have any of the ISO codes. It is an empty list of codes. To add the ones stored as a manifest resource, you can use `AddDefaults()` to include them. The initially created `LanguageCodeManager.Instance` has these defaults already added.

# Special

There is one LanguageCode that doesn’t fit with the ISO standard, “Canonical”. This has a code of * for all of the fields and is used to do the final matching or determine the canonical name of something.

``` csharp
var canonical = LanguageCode.Canonical;

Assert.AreEqual("*", canonical.IsoAlpha3);
```