### After You make one [Gitbutn.io](https://gitbutn.io/) you can add it any where after you copy the URL.

### Example:
>in README.md add img with linking ` [![alt my awesome readme](https:// <copied url> )(<Link To Any Where>)] `  
>without linking ` ![my awesome readme](https:// <copied url> ) `

### Badges:
>if you add the icon as `npm || yarn` this will call the version of the title you provided in badge and replace the subtitle with the version if it's found in `npmjs.com` if you want to disable it toggle the version button to false in Gitbutn.io, or from the long url just add `&ver=false`.

## Editing Badge from url:
>#### After`https://img.gitbutn.io/badges/?`  
You will add the main params:  

| Param | Type | For | exp | required |
| :---: | :---: | :---: | :---: | :---: |
| title | string | title text | `&title=hello` | true |
| sub | string | subtitle text | `&sub=world` | true |
| icon | string | icon image | `&icon=github` | false |
| ico | string or hex | icon color | `&ico=000` or  `&icon=black` | false |
| ltc | string or hex | title color | `&ltc=000` or  `&ltc=black` | false |
| rtc | string or hex | subtitle color | `&rtc=000` or  `&rtc=black` | false |
| lco | string or hex | icon background color | `&lco=000` or  `&lco=black` | false |
| rco | string or hex | title and subtitle background color | `&rco=000` or  `&rco=black` | false |