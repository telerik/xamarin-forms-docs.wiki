## Note Types

There are 5 different type of notes that can be used within the documentation:

- **">note"** - Use this type when you would like to share some information which the customers might find useful or interesting. 

- **">"** - Similar to the note tag, you can share some useful information. Contrary to the note tag where an image is shown, this tag is just a blue container. However, they can be used in similar scenarios. 

- **">important"** - You can use this type of note for an important message that every user should have in mind when using the control/functionality as it might lead to unexpected behavior or unintended usage of the control.

- **">caution"** - You can use it for breaking changes or similar events that will for sure affect the customers that are already using the control.

- **">tip"** - Used for suggestions, advice, sharing a possible scenario, provide links to third party resources, etc.

Below you can find a simple use case as well as the appearance in the actual documentation:

Declaration in Markdown:

![note types](https://github.com/telerik/xamarin-forms-docs/blob/master/images/note-types/notetypes-mddeclaration.PNG)

Actual Appearance:

![actual appearance](https://github.com/telerik/xamarin-forms-docs/blob/master/images/note-types/notetypes-actualappearance.png)

The notes are created through the alert_generator.rb and alert_processor.rb plugins in the /_plugins folder of the documentation. Their style can be altered through the styles.css file in the /_assets/stylesheets folder.  


