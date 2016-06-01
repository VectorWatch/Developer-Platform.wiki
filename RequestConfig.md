## RequestConfigEvent

**[vectorWatch](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference#vectorwatch).on('config', function(*event*, response) {});**

#### Public Methods and Properties

*Promise event.getAuthTokensAsync()*

Asynchronously gets the current user's authentication token, assuming a stream that requires authentication when being downloaded.

### RequestConfigResponse

The RequestConfigResponse will be passed as an argument to the "config" event callback:

**[vectorWatch](https://github.com/VectorWatch/Developer-Platform/wiki/Streams-API-Reference#vectorwatch).on('config', function(event, *response*) {})**

#### Public Methods and Properties

**[Autocomplete](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#autocomplete) response.createAutocomplete(name::String)**

Adds a new Autocomplete steps in the stream add-to-face wizard.

**[GridList](https://github.com/VectorWatch/Developer-Platform/wiki/Lists#gridlist) response.createGridList(name::String)**

Adds a new GridList steps in the stream add-to-face wizard.

**response.send()**

Once all the steps were added to the wizard, packages and sends the response back to the phone.
