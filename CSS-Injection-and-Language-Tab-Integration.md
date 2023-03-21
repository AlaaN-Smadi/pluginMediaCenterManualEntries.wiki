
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

#### Plugins Lnaguage Architecture
| plugin              | language tag                | language JSON Architecture                                                                 | Platfoem   |
| ------------------- | --------------------------- | ------------------------------------------------------------------------------------------ | ---------- |
| MCM                 | `bfLanguageSettings_en-us`  | ```javascript
 {secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}} 
 ``` | AngularJS  |
| Event               | `$bfLanguageSettings_en-US` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` | ReactJS    |
| document manager    | `$bfLanguageSettings_en-us` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` | VanillaJS  |
| secure file manager | `$bfLanguageSettings_en-us` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` | VanillaJS  |

- Target JSON Architecture: `{sections: {secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}}`
- **Maintain compatibility with the existing plugin functionality**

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

---
## Testing
Testing should be done to ensure that the plugin functions as expected after the CSS and language settings integrated. This includes testing the language-switching functionality and ensuring that all text within the plugin is translated correctly. 
