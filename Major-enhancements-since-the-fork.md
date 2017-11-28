Major enhancements since the fork

### February, 2017

- The generated data structure can be sorted so that it is easier to compare the differences between different json structures of different versions of them. 

### August, 2017

- The .net framework has been upgraded from the dinosaur 3.5 to the modern 4.5.2, thanks to @sabarnett. 

- A ["_save-back_" option](The-added-top-level-menus) is now available, which helps eliminating the extra steps opening and saving files. Check out [the details here](https://github.com/JsonCSharpClassGenerator/JsonCSharpClassGenerator/pull/10), thanks to @sabarnett. 

- Updated the [edit window](Edit-Window-Enhancements) to provide a syntax highlighting editor with better support for editing your JSON, contributed by @sabarnett.

### November, 2017

- Duplicated classes are now no longer redefined each time ([#12](https://github.com/JsonCSharpClassGenerator/JsonCSharpClassGenerator/issues/12), [pull#13](https://github.com/JsonCSharpClassGenerator/JsonCSharpClassGenerator/pull/13)) -- There is now an option on the main form that allows you to de-duplicate classes. A duplicate is defined as any class that

  + Had the same original name (so the class name only differs by the sequence number added).
  + Has the same number of fields.
  + All fields have the same name.

- Classes of the same name are now also merged together, when the structures in the Json with the same name but differing property names. So "`Content`" for example, will contain all of the fields that all of the variations of "`Content`" have. This has vastly reduced the number of classes. However, there are still some "sort of" duplicates. An example is "`Pv`" and "`Pv2`". The name of the class is based off the property name in the Json so, while the properties of these two classes are the same, we cannot legitimately call them the same thing.

For further details, please check out [#12](https://github.com/JsonCSharpClassGenerator/JsonCSharpClassGenerator/issues/12), and [pull#13](https://github.com/JsonCSharpClassGenerator/JsonCSharpClassGenerator/pull/13). Note that the de-duplicate and merge have _not_ changed the code generation, just the list of classes to be generated, so this change is language independent. Both enhancements are contributed by @sabarnett.
