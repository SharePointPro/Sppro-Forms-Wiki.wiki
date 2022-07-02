# Lookup Field

        <div class="mb-3">
          <label for="Client" class="form-label">Client Name</label>
          <select
            id="Client"
            data-freetext="true"
            data-sppro-object
            data-sp-name="Client"
            data-sp-type="Lookup"
            data-sp-include="fields,toInclude"   //optional
            class="form-control"
          >
            <option></option>
          </select>
        </div>

Options:

|attribute|type|details|
|---|---|---|
|data-freetext|true/false| Allow free text - Saving must be handled manually before item save|
|---|---|---|
|data-sp-include|comma seperated list|Include extra fields in the lookup call, to prevent making multiple calls|
