## Language API
Friday the 13th supports the use of [Language API](http://dev.bukkit.org/bukkit-plugins/languageapi/) to allow server owners to translate Friday the 13th into any language.

**NOTE: ** LanguageAPI does not translate the plugin messages for you, you must translate them yourself and update them in the language configuration file.

**NOTE: ** LanguageAPI actually finds the message in the language file for each player, where players can have their default languages set to whichever they'd like. There are some messages in Friday the 13th that are not tied to a player, therefore the console sender entity language preference is used for many things like the boss bar titles. It's recommended that if you're planning to utilize LanguageAPI to support multiple languages, you set the console sender language preference to your local dialect.