# Publisher Data

Sourcepoint's endpoints allow for consent information to be retrieved programatically via APIs. Some times, you might want to send up some piece of information to our servers when the user takes an action, so you can retrieve it when querying our consent APIs/logs.

You can do that by mutating the `action: Action` object during the `onAction` consent delegate method. Example:

```swift
// a class that implements ConsentDelegate
func onAction(_ action: Action, consents: PMConsents?) {
     action.publisherData = [
      "myUserId": try? SPCCPAArbitraryJson("abcd"),
      "someOtherInfo": try? SPCCPAArbitraryJson([1, 2, 3])
    ]
}
```

The SDK will send an object encoding your data in the shape of:
```json
{
  "publisherData": {
    "myUserId": "abcd",
    "someOtherInfo": [1, 2, 3]
  }
}
```

## Understanding `SPCCPAArbitraryJson`
The [`SPCCPAArbitraryJson`](https://github.com/SourcePointUSA/CCPA_iOS_SDK/blob/develop/CCPAConsentViewController/Classes/SPCCPAArbitraryJson.swift) encapsulates the values supported by a valid JSON. Being them, primitive types, array of primitive types, `null (nil)` or a dictionary of `[String: SPCCPAArbitraryJson]`.

The `publisherData` attribute of `Action` is of type `[String: SPCCPAArbitraryJson?]` to enforce the data being encoded as an JSON object rather than just a primitive type.