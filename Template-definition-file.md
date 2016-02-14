It's highly recommended to add a Nota definition to your template in the form of `nota.json` in the root of your template directory. An example of such a file (from the [example invoice template](https://github.com/aerix-nl/nota-invoice-template) shipped with [Nota CLI](https://github.com/aerix-nl/nota-cli)):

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
  }
}
```

## `name`
Just for readability convenience and identification. Can be any plain text string.

## `exampleData`
Recommended for use cases like development and previewing your template in the browser.

## `defaultFilename`
Fallback filename in case no output filename is specified with a render job, and the template doesn't propose a filename using the client's [`Nota.setDocumentProperty('meta', metaOptions)`](https://github.com/aerix-nl/nota/wiki/Nota-client-API#notasetdocumentpropety) API. If no build target is specified with a job, Nota will also use this default filename to check for an file extension that matches with a supported build target.

## `defaultBuildTarget`
Fallback build target when no build target is specified with a render job, and the template doesn't propose a filename with an extension that equals a supported build target (see `defaultFilename` and [build targets]()).