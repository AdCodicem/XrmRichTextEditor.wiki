#Localization
XrmRichTextEditor use the User's LCID to display the correct language.

You only need to check the **Pass record object-type code and unique identifier as parameters** checkbox in the Web Resources properties dialog on the Form editor.

To date these localization are included in the last release\:

Language name | Language name (English) | LCID | Language code
--------------|-------------------------|------|-------------
English | English | 1033 | en
Français | French | 1036 | fr

If no matching language is found then the English localization will be used by default.