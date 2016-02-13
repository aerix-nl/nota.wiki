It's highly recommended to add a Nota definition to your template in the form of `nota.json` in the root of your template directory. An example of such a file (from the [example invoice template](https://github.com/aerix-nl/nota-invoice-template) shipped with [Nota CLI](https://github.com/aerix-nl/nota-cli)):

```json
{
  "name": "aerix-invoice-nota-template",
  "exampleData": "json/preview.json",
  "defaultFilename": "example-invoice",
  "defaultBuildTarget": "pdf",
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