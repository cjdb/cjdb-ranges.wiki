The compatibility guidelines for this project outline what a user must do to correctly use this library, and what we offer in exchange. Usage that falls outside of the boundaries set by this document may result in breaking changes when upgrading to a later version.

## Library rights

The `cjdb` library reserves the following rights for itself. Each right has implications for how users conform to library usage. These library rights are very similar to the C++ Standards Committee's [SD-8 Standard Library Compatibility](https://isocpp.org/std/standing-documents/sd-8-standard-library-compatibility) guidelines and Google's [Abseil Compatibility Guidelines](https://abseil.io/about/compatibility).

* New names can, and will, be added to namespace `cjdb` over time.
   * Users should not add new names to namespace `cjdb`.
   * Users should not omit a header inclusion and make a forward declaration to reduce compilation times.
* New member functions can, and will, be added to types in namespace `cjdb` over time.
   * Users should not add their own member functions for types in namespace `cjdb`.
* Add new overloads to existing functions
   * Users should not add their own function overloads to namespace `cjdb`.
* Change return-types of functions in compatible ways.
* Make changes to an existing interface in a fashion that is backwards compatible, if those interfaces are solely used to instantiate types and invoke functions.
* Have internal namespaces that will change over time.
   * Users should not forward declare names beginning with `cjdb::detail`.
   * Users should not invoke names beginning with `cjdb::detail`.
   * Users should not friend names beginning with `cjdb::detail`.
   * Users should not reference names beginning with `cjdb::detail`.
   * Users should not instantiate names beginning with `cjdb::detail`.
   * Users should not specialise names beginning with `cjdb::detail`.
   * Users should not overload functions beginning with `cjdb::detail`.
   * Users should not use names beginning with `cjdb::detail` in any way that has been left unmentioned.

## Library guarantees

The `cjdb` library promises the following for well-behaved users.

* API compatibility will be _largely_ preserved.
   * Where API compatibility is not preserved, either guidance for upgrade or (preferably) a tool for upgrading will be provided.
* Documentation for all APIs.
* C++ Standard library compatibility.
   * This doesn't mean that you can simply change a feature from `cjdb::foo` to `std::foo` when it becomes available. 
   * The reverse is true: you  can replace `std::foo` with `cjdb::foo` and expect identical behaviour.
      * This gives you the opportunity to take advantage of extensions, such as being allowed to take the address of a function-like interface, or pass a function-like interface as an argument.