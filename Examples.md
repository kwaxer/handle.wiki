### Simple `STRING` (Model) ↔ `EV_TEXT_FIELD` (View)

Our desktop GUI has an `EV_TEXT_FIELD` and we want to hook it up to a corresponding `STRING` attribute on some class. The goals of the “controller(s)” are:

1. Move `{STRING}` content ↔ `{EV_TEXT_FIELD}.text`
    1. When relationship between M ↔ V is created
    1. When M content changes and it is appropriate to update V
1. Move `{EV_TEXT_FIELD}.text` ↔ `{STRING}`
    1. When V content changes
    1. Alternatively — when “Save” mechanism is triggered
