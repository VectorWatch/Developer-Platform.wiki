## GridList

Creating a GridList instance:

**[response](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigresponse).createGridList(name:String)**

#### Public Methods and Properties

**GridList.addOption(name:String, value:String)**

Adds new options to the current grid - to be displayed to the user as they go through the wizard.

**GridList.setDynamic(state: Boolean)**

The current grid list could also load its options dynamically by throwing the "options" event. This is useful for cases where list elements are different based on previous choices.

## Autocomplete

Creating an Autocomplete instance:

**[response](https://github.com/VectorWatch/Developer-Platform/wiki/RequestConfig#requestconfigresponse).createAutocomplete(name:String)**

This creates a new Autocomplete step in the "Add stream to face" setup wizard. The name will be used on the phone UI as well as in the other events that will be triggered subsequently.

#### Public Methods and Properties

**Autocomplete.setHint(hint:String)**

Sets the hint of this list - to be displayed on the phone while on the current step when adding the stream to a face.

**Autocomplete.addOption(name:String, value:String)**

Adds new options to the current list - to be displayed to the user as they go through the wizard.

**Autocomplete.setDynamic(state: Boolean)**

The current Autocomplete list could also load its options dynamically by throwing the "options" event. This is useful for cases where list elements are different based on previous choices or user inputs.

**Autocomplete.setAsYouType(nChars:int)**

For dynamic lists, you can set them up in such a way that once the user started typing a minimum number if characters (nChars), the "options" event will be triggered to get possible values.

This can be useful if you are dealing with large lists that you want to filter as the user types.
