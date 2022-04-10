[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

Welcome to the Aegis wiki!

# Partially supported authenticators

## 1. Steam Guard Mobile Authenticator 

See the dedicated wiki pages on:
* [importing from Steam Desktop Authenticator](https://github.com/beemdevelopment/Aegis/wiki/Adding-Steam-to-Aegis-from-Steam-Desktop-Authenticator)
* [importing from steamguard-cli](https://github.com/beemdevelopment/Aegis/wiki/Adding-Steam-to-Aegis-from-steamguard-cli)
* [using a Python library to make a new "authenticator" for use with Aegis (only?)](https://github.com/beemdevelopment/Aegis/wiki/Adding-Steam-to-Aegis-using-the-'steam'-Python-library)

## 2. Blizzard Authenticator

To enable support for Blizzard Authenticator keys in Aegis follow these steps:

1. Install [python-bna](https://github.com/jleclanche/python-bna) by using the command `pip3 install bna`
2. Create new authenticator using `bna new`. This command will output the serial number you need in step 4.
3. Produce an image with qrencode using the command `bna show-url | qrencode -t ANSI` and scan the image in Aegis. Or get secret with `bna show-secret` and manually add it to Aegis (TOTP, SHA1, 8 Digits).
4. Go to your Blizzard account and [add a new authenticator](https://account.blizzard.com/security/authenticator/attach/mobile). The Serial Number was given after running the command in step 2. The Authenticator Code will the code provided by Aegis.

[Source](https://github.com/beemdevelopment/Aegis/issues/179)
