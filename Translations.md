## Editing and contributing to translations

We are using Crowdin to manage the translations!
All you need to do is sign up with this link to become a Translator https://crwd.in/ombi

All translations made will then make it's way into Ombi.


## Manually Editing Translations

You can find all the translations in the following location:
https://github.com/tidusjar/Ombi/tree/DotNetCore/src/Ombi/wwwroot/translations

The format of the files is `{lang}.json`

Inside the translation file it is all in `json` format and should be easy to read and edit.

Example:

```
{
    "Login": {
        "SignInButton": "Sign in",
        "UsernamePlaceholder":"Username",
        "PasswordPlaceholder":"Password",
        "RememberMe":"Remember Me",
        "ForgottenPassword":"Forgot your password?"
    }
}
```

The top level property will determine what page this translation is on, in the case above it is the Login page.
The children properties then is the content on those pages e.g. `SignInButton`, this is the button on the Login page that you press to Login.

See this [PR for an example](https://github.com/tidusjar/Ombi/pull/1634)

Please note that `en.json` is the master, so if translations are missing from `de.json` for example then it will fallback to `en.json`.
