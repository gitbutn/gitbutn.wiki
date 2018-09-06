
### Example:
>in README.md add img with linking ` [![alt my awesome readme](https:// <copied url> )(<Link To Any Where>)] `  
>without linking ` ![my awesome readme](https:// <copied url> ) `

### Hints:
>if you add the icon as `npm || yarn` this will call the version of the title you provided in badge and replace the subtitle with the version if it's found in `npmjs.com` if you want to disable it toggle the version button to false in Gitbutn.io, or from the long url just add `&ver=false`.

## Editing Badge from url:
>#### After`https://img.gitbutn.io/hint/?`  
You will add the main params:  

| Param | Type | For | exp | required |
| :---: | :---: | :---: | :---: | :---: |
| txt| string | title text | `&txt=tyoe your text` | true |
| type | string | type of hint [ info | warning | danger | success ] | `&sub=world` | true |
