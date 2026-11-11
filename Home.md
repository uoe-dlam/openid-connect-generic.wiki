This repository is a fork of [openid-connect-generic](https://github.com/oidc-wp/openid-connect-generic) WordPress plug-in.

It contains some changes to support its use in the University Of Edinburgh Blogging platform.

Here is a list of changes made to the original plug-in ([details in PR #1](https://github.com/uoe-dlam/openid-connect-generic/pull/1)):

* Use of `get_site_transient` instead of `get_transient`
* Some options were moved to config:
* * 'login_button_text' => 'OIDC_LOGIN_BUTTON_TEXT',
* * 'email_format' => 'OIDC_ENDPOINT_EMAIL_FORMAT',
* * 'alternate_redirect_uri'    => 'OIDC_ALTERNATE_REDIRECT_URI',
* * 'identity_key'              => 'OIDC_IDENTITY_KEY',
* * 'identify_with_username'    => 'OIDC_IDENTIFY_WITH_USERNAME',