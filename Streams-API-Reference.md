## process.env variables

## VectorWatch

## Logger
VectorWatch.logger

## GridList

[response](#onconfigresponse).createGridList(name)

.addOption(name, value)

## createAutocomplete

[response](#onconfigresponse).createAutocomplete(name)

.setHint(hint)

.setDynamic(true|false)

.addOption(name, value)

.setAsYouType(nChars)

## OnConfigEvent

[vectorWatch](#vectorwatch).on('config', function(*event*, response) {})

### OnConfigResponse

[vectorWatch](#vectorwatch).on('config', function(event, *response*) {})

.createAutocomplete(name)

.createGridList(name)

.send()