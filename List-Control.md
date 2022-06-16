## List 

**HTML Example:**

     <sppro-table  
       data-control-name="{{Control Name}}"  
       class="bs-table-bordered" data-sp-listId="{{List GUID}}"  
       data-sp-viewId="{{View GUID}}"  
       data-sp-lookupField="{{lookup Column}"  
       data-sp-lookupType="{{lookup type, optional, default to Lookup}}">  

           <!-- Below is the buttons for adding/editing/deleting items -->
           <button 
                 type="button"                 
                 sppro-button-add  
                 data-url="{{URL of add item Sppro Form}}"   
                 class="btn btn-dark btn-sm no-round">  
                     <i class="fa-solid fa-plus"></i>Add  
             </button>

            <button  
                sppro-button-edit  
                data-url="{{URL to edit item Sppro Form}}"  
                type="button" disabled class="btn btn-secondary btn-sm no-round">  
                       <i class="fa-solid fa-pen"></i> Edit
             </button>

             <button   
                  sppro-button-delete 
                  type="button" 
                  disabled 
                  class="btn btn-danger btn-sm no-round">  
                  <i class="fa-solid fa-trash-can"></i> Delete
              </button>
              
              <!--Tabulator table will render below -->
             <div class="sppro-table mt-2"></div>

    </sppro-table>

## Add / Edit Modal
* If add / edit buttons a present, it should be directed to a Sppro Form that will add/edit items to the list. 
* If a `data-sp-lookupField` attribute exists, it will automatically populate this field with the itemId
* If it is a new item (no item ID), the item Id will be added after save.

## Customize view query with Caml
If we need a more complex caml query, we can set the preRender property camlQuery in javascript:

**Example**   
`sppro.preRenderControl("ControlName", "camlQuery", <Eq><FieldRef Name="my_x0020_field"><Value Type="Number">${a.value}</Value></FieldRef</Eq>)`

## Update fields on add/edit form with JavaScript
If you need to update the add/edit form pragmatically you can use :

//Wait until controls are loaded  
`sppro.onReady(() => {`  

  `sppro.controls["controlName"].addEdit_Fields= () => {`
    `return `{"Title":"title","internal_x0020_Name":"any value"}`;`
  `};`

`});`


## Details
|  Details|    |
|---|---|
|   **Underlying Library**  | Tabulator http://tabulator.info/     |
|   **Tabulator Object**   | `sppro.controls[controlName].$element` |  

## Methods
|  Methods|    |
|---|---|
| sppro.controls[ControlName].fields() | function that returns an object that populates the add/edit form. example: `{internalName: value} `|



