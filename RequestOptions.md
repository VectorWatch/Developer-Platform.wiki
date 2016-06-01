## RequestOptionsEvent

#### Public Methods and Properties

**event.req.body.settingName**

The name of the current step name in the wizard, as defied in the "configure" event while calling response.createAutocomplete(name) or the response.createGridList(name)

**[UserSettings](#usersettings) event.getUserSettings()**

Object with the selections the user made in the wizard so far

## RequestOptionsResponse

#### Public Methods and Properties

**response.addOption(name:String[, value:String])**

Adds a new options to the current list

**response.send()**

Packages and sends the response back to the phone

## UserSettings

#### Public Methods and Properties

**UserSettings.settings**

Key-value object with the selections that the user made.