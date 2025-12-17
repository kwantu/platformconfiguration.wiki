## V8FormsAPI

This API will enable external form system to interact with the V8 platform. 

With the initial understanding of the system config generated knockout+wijmo forms interact with the system with fixed inline function calls and invokes relevant functions to fetch, validate and save data.

With this new API we can use separate independent JSON forms that now can interact with the V8 platform. Our approach would be 

`
JSON Form (LLM generated)
        ->
JSONFormRenderer
        ->
FormRuntimeAPI 
        ->
Existing app.js / services / workflows (System Libraries)
`






  