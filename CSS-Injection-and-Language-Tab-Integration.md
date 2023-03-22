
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

#### Plugins Lnaguage Structure
     
| plugin                  | language tag                   | Language Structure in db            | component handle compatibility state |
| ----------------------- | ------------------------------ | ----------------------------------- | ------------------------------------ |
| MCM                     | bfLanguageSettings_en-us       | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| Event                   | $bfLanguageSettings_en-US      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| document manager        | $bfLanguageSettings_en-us      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| secure file manager     | $bfLanguageSettings_en-us      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| loyaltyPlugin           | $bfLanguageSettings_en-us      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| notesPlugin             | $bfLanguageSettings_en-us      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| kanbanBoardPlugin       | $bfLanguageSettings_en-us      | `{sectionKey:{labelKey:{}}, ...}`   | handled                              |
| videoNotesPlugin        | $LanguageSettingTag_en-us      | `{labelKey:{}, ...}`                | Not Handled                          |
| fileManagerPlugin       | No Language Tab - can be added | -----------                         | -----------                          |
| taskManagerPlugin       | No Language Tab - can be added | -----------                         | -----------                          |
| upVotePlugin            | No Language Tab - can be added | -----------                         | -----------                          |
| pluginMediaCenterRSS    | No Language Tab - No need      | -----------                         | -----------                          |
| outlineActionItemFolder | No Language Tab - No need      | -----------                         | -----------                          |
| acknowledgementPlugin   | No Language Tab - No need      | -----------                         | -----------                          |

### Platforms Requirements
1. **VanillaJS** 
   - Add bfString attribute to HTML tags in the HTML file and all elements that added by scripts
2. **ReactJS** 
   - Add bfString attribute to HTML tags in all components
3. **AngularJS** 
   - Add bfString attribute to HTML tags in all templates

#### Platforms Shared Requirements
- Update plugin.json file to enable Language Settings by adding `language` Object with three properties: 
  - `enabled` as true value to enable the language 
  - `languageJsonPath` Relative path of languages.json file 
  - `tagName` to get the old language strings, but we should solve the difference in objects 
- Update `init` method, where we are initialaizing the language strings 
- Remove old language strings functionalities and files and replace them by SDK Language Settings
- **Maintain compatibility with the existing plugin functionality**

---
## Testing
Testing should be done to ensure that the plugin functions as expected after the CSS and language settings integrated. This includes testing the language-switching functionality and ensuring that all text within the plugin is translated correctly. 
