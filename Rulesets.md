## From UI
Adding new rule can be done from UI by clicking `+` btn in the Hurl main window.

## From UserSettings.json
You can add new rules into `AutoRoutingRules` property, which itself is a list of Rules Objects. Each rule object should contain 2 properties 
  - `Rules` : it can be a single rule or multiple rules. (rules are prioritiesed, so first rule that matches will trigger the opening of browser)
  - `BrowserName`: The value should be a Browser name that matches one of the `Browsers` names. which will be opened once a rule from the `Rules` property matches. Use `_Hurl` value to open Hurl

Sample Json file for more advanced editing.... 
```json
{
  "Browsers": [
    {
      "Name": "Firefox Nightly",
      "ExePath": "C:\\Program Files\\Firefox Nightly\\firefox.exe"
    },
    {
      "Name": "Google Chrome Dev",
      "ExePath": "C:\\Program Files\\Google\\Chrome Dev\\Application\\chrome.exe"
    }
  ],
  "AutoRoutingRules": [
    {
      "Rules": ["g$*.google.com*"],
      "BrowserName": "Google Chrome Dev"
    },
    {
      "Rules": ["https://github.com/u-c-s", "r$.*open\\.spotify\\.com.*"],
      "BrowserName": "Firefox Nightly"
    }
  ]
}
```

## Rule Check Mode Description
- `Regex`: rule should start with `r$` to activate Regex mode. Use https://regex101.com with (.NET/C# flavor) to test ur rules.
- `Glob`: rule should start with `g$` for hurl to detect glob mode. continue writing ur actual rule after that. Use https://www.digitalocean.com/community/tools/glob to test ur rules
- `String`: This does simple text matching. triggers if ur URL matches exactly with this plain text rule. no prefixes
- `Domain`: Simply the domain part of a URL, ex: For the URL `https://github.com/u-c-s/hurl`, `github.com` is the domain. 