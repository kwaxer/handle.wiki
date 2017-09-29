## Simple Model ↔ View

At a minimum, the MVC library will represent a direct mapping between presentation elements and model object attributes, facilitating REST or CRUD as guiding architecture when data must be moved from M ↔ V. The “hooking up” of an M to a V will not only involve references to an M and a V, but may include additional specification and metadata information required to effect the “hook up”.

## Complex Models ↔ View (List + Detail)

Sometimes, a View is a List View of Model items. Sometimes the list is associated with a Detail View. This presents us with a common structure of a List View + Detail View.

The List View may or may not have editable content. Examples of an editable List View might be an EV_GRID with editable items, which may correspond to Model attributes.

A Detail View can stand alone, but it may be driven by a List View, where when a list item is selected, the Detail View is populated with Model object View controls and data.

List and Detail Views can be independent of each other or they can work together. They may also be structured as trees (i.e. Detail Views which contain List Views and so on).

## Factories and Hookups

Who has responsibility for performing the “hookup” process between the Model and the View? A Model can be given a View, which means the Model has a hookup mechanism. The View can have a similar mechanism, where it is given a Model and performs a hookup to it. Another variant will have a separate Factory, which might be given both a Model and a View to hook together. This gives Models and Views a need to “know how”, which is not what the Model is about.

Perhaps a better design for a Factory to have routines which take Models and Views and hook them up. Another variant is for the Factory to have functions which take Models of particular types and produce View of a corresponding type, shaped by the specifications and metadata provided, and produced on-demand, where they can be placed into the GUI as they are needed.

For example: One might have a Factory which takes a BOOLEAN Model attribute, with specifications and metadata into one of several functions, each function producing a variant View (e.g. checkbox, radio button, toggle button, and so on).

Using the Factory Pattern, one could imagine lots of factory methods, ranging from ones producing simple Label + Field combinations to entire dialogs and windows.

> **Note.** It is interesting to note that the EV_DIALOG, EV_MESSAGE_DIALOG and others like it are already headed down this line of thought. For example: A message dialog is created with and given specifications which control its appearance and behavior. The controller parts of the MVC paradigm are handled for you in calls like `set_buttons_and_actions’, where this factory method results in buttons with “hooked up” action agents as controllers.

## Polished Presentation

How far ought the MVC library paradigm extend? The MVC may well do a hard stop at the hooking up of controllers between Models and Views, even going so far as to construct complex Model-View-Controller structures in the form of entire windows and dialogs. However, part of the final polish may also want to include text data masking and validation.

### Masking

Some textual data can be stored in a form far different than its presentation. As already noted above, data may well be converted from its base Model form into a form more suitable for presentation (e.g. {DATE} and {DATE_TIME}).

When unconstrained textual data is presented to the user in an initial format (e.g. MM/DD/YYYY for {DATE}), the text control presenting the string will allow the user to change the data in ways that will not allow it to be easily and reliably translated from the View back to the acceptable Model form.

Controlled text masking allows the View to maintain a valid structure to the textual input. This facilitates conversion from the View back to the Model.

### Validation

Like the notion of masking, validation is not only a part of the presentation, but is a key partner in ensuring data in the View is correct before it is sent through the controller back to the Model.

While masking can control the positions, types, and ranges of characters in textual input, it may not be able to validate that the characters used are correct for the particular data element being worked with.

For example: 99/99/9999 may satisfy a data mask, but the month and day ranges do not extend beyond 12 and 31, respectively. The second layer of controlling the work of the View is a validation mechanism, which ensures the typed text is valid before the controller of our MVC is allow to move the data from the View back to the Model.

### Masking and Validation Minimum API

It may well be enough for the MVC library to provide hooking commands and queries, which it uses to communicate with potential masking and validation elements. For example:

* is_valid_mask_layout → tells the MVC that the data is properly formatted and ready for conversion back to the Model from the View.
* is_valid_content → tells the MVC that the data has valid content and might include is_valid_mask_layout as a part of its BOOLEAN Result computation.

Having masking and validation queries allows the MVC to confidently make the conversions both to and from Model and View.
