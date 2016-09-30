The Vector Operating System comes with a set of pre-defined icons that you can use in the streams that you create.

Each icon has a corresponding UTF-8 code listed in the table below.

To test these, I would start from the "Hello World" stream sample, and replace the following line:

```js
    response.setValue("Hello World!");
```

With this one: 

```js
    response.setValue("Hello " + String.fromCharCode(0xe000));
```

This will print the word "Hello" followed by the "Steps" icon.

Here is a full list of all the icons that you can use in your streams:

|UTF8 Code|Corresponding Icon|
|---|---|
|e000|Steps|
|e001|Location pin|
|e002|Calories|
|e003|Event|
|e004|Sunny|
|e005|Clear night|
|e006|Partly cloudy|
|e007|Mostly cloudy|
|e008|Cloudy|
|e009|Foggy|
|e00a|Windy|
|e00b|Showers|
|e00c|Freezing rain|
|e00d|Freezing drizzle|
|e00e|Mixed rain and snow|
|e00f|Snow|
|e010|Storm|
|e011|Thunderstorm|
|e020|Cost|
|e021|Destination|
|e022|Upwards trend (multiplier)|
|e023|Driver|
|e024|Birthday|
|e025|Instagram logo|
|e026|Facebook logo|
|e027|Twitter logo|
|e028|Pinterest logo|
|e029|Speed|
|e02a|Average speed|
|e02b|Time|
|e02c|Pace|
|e02d|Average pace|
|e02e|Comment|
|e02f|Like|
|e030|Facebook share|
|e031|Message|
|e032|Tweet|
|e033|Twitter like|
|e034|Post|
|e035|Retweet|
|e036|Engagement|
|e037|Clicks|
|e038|Twitter reply|
|e039|Downwards trend|
|e03a|Follow|
|e03b|Notification|
|e03c|Reach|
|e03d|Connect|
|e03e|Watch battery|
|e03f|Phone battery|

