
## 1. Plugin CSS Injection

### Overview
The goal of this project is to integrate CSS injection into plugins. This will make the plugin easier to maintain and provide the ability for admin to create custom css layouts. 

### Changes
- Merge all CSS files into one file **"layout.css"**
- Delete old CSS files
- clean up the HTML of removed files references
- Update **Gulp** to reflect our changes 

#### Note
- Ensure that the new CSS file is loaded in the correct order for the plugin to work properly
- We will not include third party libraries css files.
- In current sprint we are only including backward compatible plugins (they don't previously have layouts or layouts have a compatible db structure )

## 2. Language Settings Integration

### Overview
The goal of this project is to integrate SDK Language Settings into plugins.

#### Requirements
- Add `bfString` attribute to HTML tags in the HTML file and all elements that are dinamicly injected
- Use `buildfire.language.get(options, callback)` for component calls, like toast ...
- Update plugin.json file to enable Language Settings by adding `language` Object 
- Update `init` method, where we are initialaizing the plugin, so we excute everything inside the callback of `buildfire.language.onStringsReady`
- clean up the code: Remove old language strings functionalities, files and references

#### Note
- In current sprint all selected plugins have a compatible db structure and we could ensure the backward compatibility by assigning `language.tagName` property in plugin.json with the old db tag

#### Plugins current Lnaguage and CSS backward Compatibility 

```javascript
// expected language db structure
{
    strings:{
        sectionKey:{
            labelKey:{}, ...
        }, ...
    }
    // or
    sectionKey:{
        labelKey:{}, ...
    }, ...
}
```

```javascript
// expected layout db structure
{
    design:{
        selectedLayout:{},
    },
    // or
    {
        selectedLayout:{},
    }
}
```

| plugin                  | language tag                     | design tag    | compatible | remarks                                                         |
| ----------------------- | -------------------------------- | ------------- | ---------- | --------------------------------------------------------------- |
| document manager        | `$bfLanguageSettings_en-us`      | No Design Tab | Yes        | ----                                                            |
| secure file manager     | `$bfLanguageSettings_en-us`      | No Design Tab | Yes        | ----                                                            |
| onDemandPlugin          | `remorozsxLanguageStrings_en-us` | No Design Tab | Yes        | ----                                                            |
| notesPlugin             | `$bfLanguageSettings_en-us`      | No Design Tab | Yes        | ----                                                            |
| LMS                     | `$bfLanguageSettings_en-us`      | No Design Tab | Yes        | ----                                                            |
| kanbanBoardPlugin       | `$bfLanguageSettings_en-us`      | No Design Tab | Yes        | ----                                                            |
| fileManagerPlugin       | No Language Tab                  | No Design Tab | Yes        | language could be added                                         |
| taskManagerPlugin       | No Language Tab                  | No Design Tab | Yes        | language could be added                                         |
| upVotePlugin            | No Language Tab                  | No Design Tab | Yes        | language could be added                                         |
| acknowledgementPlugin   | No Language Tab                  | No Design Tab | Yes        | No need to add language                                         |
| outlineActionItemFolder | No Language Tab                  | `Settings`    | Yes        | No need to add language                                         |
| pluginMediaCenterRSS    | No Language Tab                  | `RssFeedInfo` | No         | two layouts stored in db, and both are strings                  |
| videoNotesPlugin        | `$LanguageSettingTag_en-us`      | No Design Tab | No         | messing sectionKey in language                                  |
| MCM                     | `bfLanguageSettings_en-us`       | `MediaCenter` | No         | two layouts stored in db, and both are strings                  |
| Event                   | `$bfLanguageSettings_en-US`      | `eventDesign` | No         | layout is stored id db as a string with defferent property name |

## Testing
Testing should ensure that all language strings are loaded correctly and all css styles are correctly applied 