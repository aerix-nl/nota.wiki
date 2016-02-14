It's highly recommended to add a definition for Nota to your template, in the form of `nota.json` in the root of your template directory. An example of such a file (from the [example invoice template](https://github.com/aerix-nl/nota-invoice-template) shipped with [Nota CLI](https://github.com/aerix-nl/nota-cli)):

```json
{
  "name": "aerix-invoice-nota-template",
  "exampleData": "json/preview.json",
  "defaultFilename": "example-invoice.pdf",
  "paperSize": {
    "format": "A4",
    "orientation": "portrait",
    "margin": {
      "top": "15mm",
      "left": "21mm",
      "right": "21mm",
      "bottom": "15mm",
      "deferHorizontal": true,
      "deferVertical": false
    },
    "border": "0cm"
  },
  "timeouts": {
    "resourcesLoaded":      1500,
    "templateInitSlow":     500,
    "templateInitDead":     2000,
    "templateRenderSlow":   500,
    "templateRenderDead":   2000,
    "errorAbort":           1000
  }
}
```

## `name`
Just for readability convenience and identification. Can be any plain text string.

## `exampleData`
Recommended for use cases like development and previewing your template in the browser.

## `defaultFilename`
Fallback filename in case no output filename is specified with a render job, and the template doesn't propose a filename using the client's [`Nota.setDocumentProperty('meta', metaOptions)`](https://github.com/aerix-nl/nota/wiki/Nota-client-API#notasetdocumentpropety) API. If no build target is specified with a job, Nota will also use this default filename to check for an file extension that matches with a supported build target (also see the [About build targets](https://github.com/aerix-nl/nota/wiki/About-build-targets) page).

## `paperSize`

## `timeouts`
These will override the defaults in the Nota [`default-config.json`](https://github.com/aerix-nl/nota/blob/master/config-default.json). Leave omitted the use the defaults. You can use this override to tighten the timings of your render loop and increase performance. Use carefully, because too tight timeouts will mistake a heavy render job for a crashed one and kill it prematurely.
##### `resourcesLoaded`
##### `templateInitSlow`
##### `templateInitDead`
##### `templateRenderSlow`
##### `templateRenderDead`
##### `errorAbort`