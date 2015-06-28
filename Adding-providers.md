# What is a provider?
A provider is the way streams collects data from remote servers for use in streaming media. Each provider is specific to a website, and its nuances in how it presents its data. This means websites or APIs that could not be covered by one crawling algorithm can be used together to collect as much media as possible. 

The providers system has been written to be modular and expandable - you can have as many or as few providers as you like. You can even write your own.

# How it works
NB: This is subject to change but on a high level everything *should* remain the same.

There is a module `providers` which is not for general access but contains `.py` files for each of the providers. When `streams.search.do_search(term)` is called each provider in this module is queried for the given term. A list of all the results from all the providers is then returned by the function.

*NB: In future versions the list will be trimmed to remove duplicates. This will be done intelligently, taking into account peers, quality etc.*

## Adding 3rd party providers
If you have downloaded a provider from an external source, firstly make sure it is not malicious as I hold not responsibility or guaranty for its legitimacy. Once you have done this the step are simple:

*NB: Again this is subject to change, almost certainly, for greater easy of use*

1. Drop the provider `.py` file into `streams/search/providers` folder
2. Open `streams/search/providers/__init__.py` and add the file name, as a string (minus the `.py`), to the `__all__` list at the top of the file. For example `yts.py` becomes `'yts'`, a configuration with multiple providers could look something like this: `__all__ = ['yts', 'tpb', 'kat']`
3. Add an import to the top of `__init__.py` i.e. `from streams.search.providers import yts` 
4. The provider (if written correctly) is now used in streams searches

## Writing your own provider
A provider is very flexible, however a few requirements must be for-filled. Apart from this you can do what you like within it (for better or worse!). These requirements are:

1. All logic is encapsulated in a class, which is instantiated at the bottom of the file with the name `provider` i.e. `provider = YTS()`
2. The provider **must** inherit from `generic.GenericProvider`
3. The `__init__` method must also call `GenericProvider.__init__()` with the correct arguments. This is best done by using `super()`
4. It must override the `do_search` function in `GenericProvider`, otherwise it is pretty useless!

Other than this you can fill the file with as many other functions, variables or classes as you like. Keep in mind how much adding in terms of impact on speed of search.

## Pull requests
If you think you have written a high-quality, reliable provider that should be included in streams submit a pull request and ill give it a look. Also make sure you write a test for it!

*This system was inspired by sickbeard's searching logic*