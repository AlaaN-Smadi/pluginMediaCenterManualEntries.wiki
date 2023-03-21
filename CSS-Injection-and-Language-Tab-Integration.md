
## 1. Plugin CSS Injection

### Overview
The goal of this project is to integrate CSS injection into plugins. This will make the plugin easier to maintain and provide the ability for admin to create custom css layouts. 

### Changes
- Merge all CSS files into one file **"layout.css"**
- Delete old CSS files

### Requirements
- Update **Gulp** to reflect our changes 
- Ensure that the new CSS file is loaded in the correct order for the plugin

## 2. Language Settings Integration

### Overview
The goal of this project is to integrate SDK Language Settings into plugins.

### Changes
1. Update the HTML tags to show text strings from language bfString
2. Update the JS functionalities and init method to use the language get method when needed
3. Remove old JS files

#### Plugins Lnaguage Structure
<table>
<tr><td> plugin </td> <td> language tag </td> <td> Language JSON Structure </td> <td> Platfoem </td></tr>
<tr><td> MCM </td> <td> bfLanguageSettings_en-us  </td> 
<td>

```javascript
{sectionKey: {
    labels: {
        labelKey: { 
                title: "title text", 
                defaultValue: "something"
            }
        }
    }
}
```
</td> <td> AngularJS </td></tr>
<tr><td> Event               </td> <td> $bfLanguageSettings_en-US </td> 
<td> 

```javascript
{sectionKey: {
    labels: {
        labelKey: { 
                title: "title text", 
                defaultValue: "something"
            }
        }
    }
}
``` 
</td> <td> ReactJS </td></tr>
<tr><td> document manager    </td> <td> $bfLanguageSettings_en-us </td> 
<td> 

```javascript
{sectionKey: {
    labels: {
        labelKey: { 
                title: "title text", 
                defaultValue: "something"
            }
        }
    }
}
```
 </td> <td> VanillaJS </td></tr>
<tr><td> secure file manager </td> <td> $bfLanguageSettings_en-us </td> 
<td> 

```javascript
{sectionKey: {
    labels: {
        labelKey: { 
                title: "title text", 
                defaultValue: "something"
            }
        }
    }
}
```
 </td> <td> VanillaJS </td></tr>
</table>

#### Target JSON Structure
```javascript
{sections: {
    sectionKey: {
        labels: {
            labelKey: { 
                    title: "title text", 
                    defaultValue: "something"
                }
            }
        }
    }
}
```

### Platforms Requirements
1. **VanillaJS** 
   - Add bfString attribute to HTML tags in the HTML file and all elements that added by scripts
2. **ReactJS** 
   - Add bfString attribute to HTML tags in all components
3. **AngularJS** 
   - Add bfString attribute to HTML tags in all templates

#### Platforms Shared Requirements
- Update `init` method, where we are initialaizing the language strings 
- Remove old language strings functionalities and files and replace them by SDK Language Settings
- **Maintain compatibility with the existing plugin functionality**
- Update plugin.json file to enable Language Settings by adding `language` Object with three properties: 
  - `enabled` as true value to enable the language 
  - `languageJsonPath` Relative path of languages.json file 
  - `tagName` to get the old language strings, but we should solve the difference in objects 

---
## Testing
Testing should be done to ensure that the plugin functions as expected after the CSS and language settings integrated. This includes testing the language-switching functionality and ensuring that all text within the plugin is translated correctly. 
