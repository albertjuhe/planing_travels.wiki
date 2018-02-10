## Install
```
composer require translator
```
### Translation Files

We will store the translations in a XLIFF file format

Symfony will try to find this files in:

1. the translations/ directory
1. the src/Resources/<bundle name>/translations/ directory;
1. the Resources/translations/ directory inside of any bundle. 

In this project we will store the translations following option 1.
Creating xliff english file: message.en.xlif

```xml
<?xml version="1.0"?>
<xliff version="1.2" xmlns="urn:oasis:names:tc:xliff:document:1.2">
    <file source-language="en" datatype="plaintext" original="file.ext">
        <body>
            <trans-unit id="1">
                <source>Welcome</source>
                <target>Welcome</target>
            </trans-unit>
            <trans-unit id="2">
                 <source>MyMaps</source>
                 <target>My maps</target>
            </trans-unit>
        </body>
    </file>
</xliff>
```
 