You can create plugins to extend SnowMail in the following ways:
- Add customized inputs (e.g. a captcha)
- Validate forms with more advanced validation criteria than SnowMail supports
- Send contact form submissions through a transactional email service provider (e.g. SendGrid) instead of SMTP
- Send contact form submissions through a webhook
- Run code whenever a form is saved (useful for triggering a website build)

Place plugin JARs in `data/plugins` and restart SnowMail.

For information on creating your own plugins, see [Developing Plugins](https://github.com/TrueWinter/SnowMail/wiki/Developing-Plugins).

## Official Plugins

A few official plugins are published alongside SnowMail.

> [!IMPORTANT]
> Keep these plugin versions in sync with SnowMail to avoid issues.


### ReCAPTCHA

This plugin adds a captcha widget and validation code for reCAPTCHA.

You will need to set the following metadata properties:
- `recaptcha-secret`: Website secret
- `recaptcha-sitekey`: Website sitekey

Then, add the reCAPTCHA input to the form. Leave the metadata placeholders as is, they'll be automatically replaced with the metadata values.

### SnowCaptcha

This plugin adds a captcha widget and validation code for [SnowCaptcha](https://github.com/TrueWinter/SnowCaptcha/).

You will need to set the following metadata properties:
- `snowcaptcha-src`: URL of the SnowCaptcha JavaScript file (e.g. https://snowcaptcha.example.com/build/captcha/captcha.js)
- `snowcaptcha-host`: URL of your SnowCaptcha instance (e.g. https://snowcaptcha.example.com)
- `snowcaptcha-secret`: Website secret
- `snowcaptcha-sitekey`: Website sitekey

Then, add the SnowCaptcha input to the form. Leave the metadata placeholders as is, they'll be automatically replaced with the metadata values.

### Webhook

This plugin sends a POST request to the URL of your choice. After installing the plugin, a config file will be created in `data/plugins/Webhook`. Modify the config file as needed and restart SnowMail.

The requests will have a JSON body:
- `submit` event:
```json5
{
  "type": "submit",
  "values": {
    // "input-name" will be the name of the input
    "input-name": {
      "input": {
        // Input object
      },
      // The value as a string
      "value": "Lorem ipsum"
    }
  }
}
```
- `save` event:
```json5
{
  "type": "save",
  "form": {
    // Form object
  }
}
```