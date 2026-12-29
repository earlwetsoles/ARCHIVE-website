# Shopping Meta

For GitHub Pages, put index.html and foodData.json side by side in the folder you want to serve. Keep the capitalization. If you have a homepage, use a subfolder such as grocery. Open the published folder URL. To preserve an old grocery-tool.html link, you can rename index.html to grocery-tool.html instead.

For a desktop preview, open the HTML directly and select foodData.json when prompted. Reload to choose an updated file. Selecting a file only previews it.

## Editing the guide

Edit foodData.json in GitHub with the pencil button, commit your changes and refresh after the site updates. The file is a single array surrounded by square brackets. Separate entries with commas and leave off the final comma. To add a food, copy an existing entry or start with this example.

```json
{
  "id": "example-food",
  "name": "Example food",
  "category": "New aisle",
  "icon": "🛒",
  "meta": "Your quick takeaway",
  "description": "Your longer notes",
  "tidbits": [
    {"label": "How to choose", "text": "Your shopping tip"},
    {"label": "Nutrition", "text": "Your notes"}
  ],
  "items": [
    {"id": "option-one", "name": "Option one", "priceType": "Standard"}
  ]
}
```

Only id and name are required. Use a unique, stable text id for every food and a distinct id for each option within it. Category creates an aisle automatically. Without items, the food itself becomes the shopping option. Add as many tidbits as you want. Use source and sourceUrl for a reference. Optional isDirtyDozen and isCleanFifteen flags take true or false without quotes. The filters reflect only your entries. Nothing updates from outside sources.

Bookmarks and list entries stay in that browser's local storage when available. List entries keep their original names until removed. Tap Added to remove an option, or use the × in My list. Clearing site data removes lists and bookmarks.
