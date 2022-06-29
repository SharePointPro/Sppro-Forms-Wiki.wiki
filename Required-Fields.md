# Required Fields

To make a field required declaratively add _data-sp-required_ to the element which has data-sp-name= declared.  
*Example*:  
   
`  <select`  
          `id="Client"`  
          `data-freetext="true"`  
          `data-sppro-object`  
          `data-sp-name="Client"`  
          `data-sp-type="Lookup"`  
          `class="form-control"`  
          `data-sp-required`  
        `></select>`   

Optionally to make a field required add the internal name to sppro.requiredFields

*Example*:  
   `sppro.requiredFields.push('Internal_x0020_name')`
