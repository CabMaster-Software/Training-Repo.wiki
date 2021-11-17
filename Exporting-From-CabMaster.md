# Exporting From CabMaster
In order to work on git, CabMaster's files need to be exported into xml.

Using the following settings outputs each cabinet as a separate file with all fields present:

![image](https://user-images.githubusercontent.com/69665113/141727491-5f66612e-66a9-4332-8bf4-edb377d50710.png)

> it is recommended that a full export is used when exporting for git, this ensures that the content exported always matches what is on git.

Ensure that you are exporting as xml

![image](https://user-images.githubusercontent.com/69665113/142299074-3a0724de-4ad9-4d4e-aa93-6bcd66a7da1c.png)

To save the exported settings as defaults the save as default button can be used or the registry key ExportFiltersDefault can be set to :

```
1000000111000001111011111
```
> ❗ Make sure you have the right branch checked out when exporting

## Changing a Cabinet

When changing properties or sections that are not imported in a cabinet or item, a shortcut can be used that avoids re-exporting the entire library.

### Steps:

1. Place the cabinet in List view
2. Make changes to the cabinet
3. Do a Full Drawing export (file → export full drawing)
4. Export over the library the cabinet is from (using the same settings above)
5. Stage only the changes in the cabinet you deliberately made
6. push your changes

![example](https://user-images.githubusercontent.com/69665113/141861331-b4bddda3-8e29-4341-9df1-466a2c56cab4.gif)
>Steps 3 & 4

## Changing a library Property

When changing a library property it is recommended that you re-export the whole library after the change:

### Steps:

1. Make the change you want to the library

2. Save the library

3. Do a full export of the library

4. Stage and commit only the changes you wanted to make

![example2](https://user-images.githubusercontent.com/69665113/141861758-4a60b548-2052-4e77-b3ed-7ce6f5539602.gif)

