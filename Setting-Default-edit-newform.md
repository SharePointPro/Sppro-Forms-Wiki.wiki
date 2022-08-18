Sppro Forms Flow:

Create List called Sppro_Navigation
Make it hidden and no crawl:
`sppro._spfi.web.lists.getById('{37d9f444-b479-4036-a613-a5555f891028}').update({Hidden: true, NoCrawl:true})`

update the content type NewFormUrl

`const updateProperties = { `
    `NewFormUrl : '/sites/home/SitePages/sppro%20forms/sppro-redirect-new.aspx'`
`}`

`//needs to be done via REST, as the pnpjs doenst allow to update content types, below is just a example does not work`
`sppro._spfi.web.lists.getById('5fbef614-c33f-4996-ab8f-f07f87b22ee4').update(updateProperties)`


`sppro._spfi.site.getContextInfo().then(context => {`
    `$.ajax({`
    `url: `https://gatewaysynergyrecruitment.sharepoint.com/sites/home/_api/web/lists('A67A0B69-0870-4FA5-B0F4-0CD9CC5A9BC1')/contentTypes('0x010019BD07054B9F5E4BA1AA705EB45F39F200995690311576394C8271864A9CA49B4C')`,`
    `type: "POST",`
    `headers: `
         `{              `
             `"Accept": "application/json",           `
             `"Content-Type": "application/json;charset=utf-8",`
            `"IF-MATCH": "*",`
             `"X-HTTP-Method": "MERGE",`
             `"X-RequestDigest": context.FormDigestValue`
         `},`
    `data: JSON.stringify({"NewFormUrl":"/sites/home/SitePages/sppro forms/sppro-redirect-new.aspx", "EditFormUrl":"/sites/home/SitePages/sppro forms/sppro-redirect-edit.aspx","DisplayFormUrl":"/sites/home/SitePages/sppro forms/sppro-redirect-disp.aspx"})`
`})`
`})`

