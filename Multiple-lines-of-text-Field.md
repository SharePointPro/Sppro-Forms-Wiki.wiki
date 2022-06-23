## HTML Example:
  <textarea
   id="aId"
   data-sppro-object 
   data-sp-name="FieldName"
   data-sp-type="Multiple lines of text"
  ></textarea>


## Multiple lines of text Field
If the control is setup as plain text, a <textarea> will be rendered.

If a control is setup with Rich text enabled then a Rich text WYSIWYG control is rendered.

## Details
|  Details|    |
|---|---|
|   **Underlying Library**  | Tabulator https://xdsoft.net/jodit/     |
|   **Jodit Object**   | `sppro.fieldControls[column]` |  

## Custom Jodit Constructor
You can enter a custom Jodit Constructor by entering in JSON into the customConstructor of the element. example:

`<textarea customConstructor="{beautifyHTML: false, width: "100%", enter: "br", enterBlock: "div", tabIndex: tabIndex };"`
 `></textarea>`
