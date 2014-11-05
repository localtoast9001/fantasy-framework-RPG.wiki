The content system is a common set of schemas and distribution formats that allow content developers to share and integrate game content.

# The Content Object
The content object is the base class of all distributable content and describes a self-contained game entity, ex. an item, spell, monster, character class, race, adventure, or campaign module. Content must explicitly reference other dependent, but separate, content either in descriptions or in other schematized elements.

## Common Attributes
+ **Id** - The unique identifier of the content. This is in GUID or UUID format.
+ **Version** - The version of the content in four part numeric format. Content can be revised to fix typos or other mistakes. This attribute tracks the specific revision.
+ **Name** - A friendly name that is used for informative purposes and can be displayed to a user instead of the Id. The language used for the name is not specified. 
+ **Description** - The full description of the content in description mark-up. The language of the text is not specified.
