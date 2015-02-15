MfGames Culture CIL is a C# library for describing and working with cultural elements, including ones that don't exist in the modern world. It is built on as many standard codes as possible while still focusing on non-standard elements, such as different calendars and languages.

# Standards

In an attempt to introduce type-safety along with reducing memory pressure, different codes are implemented as proper objects.

* [Language Codes](Language Codes) (ISO 639)
* [Country Codes](Country Codes) (ISO 3166)
* [Language Tags](Language Tags) (IEFT)

# Calendars

Another major aspect of the library is to create flexible calendars that are not required to conform to the limitations of `System.Globalization.Calendar`, such as having years, months, or days. Instead, any element can be created specifically for that system.

# Cultures

To pull everything together, a `CultureSystem` is used to represent the calendars, names, and formats of a culture.