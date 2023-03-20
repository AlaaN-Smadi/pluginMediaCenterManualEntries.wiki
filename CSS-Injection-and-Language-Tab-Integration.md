
## 1. Plugin CSS Injection

### Overview
The goal of this project is to integrate CSS injection into plugins. This will make the plugin easier to maintain and provide the ability for admin to create custom css layouts. 

### Functional Requirements
- Merge all CSS files into one file **"layout.css"**
- Delete old CSS files

### Technical Requirements
- Update **Gulp** to reflect our changes 
- Ensure that the new CSS file is loaded in the correct order for the plugin

## 2. Language Settings Integration

### Overview
The goal of this project is to integrate SDK Language Settings into plugins.

### Functional Requirements
- Use SDK methods to enable language functionalities by adding all language strings to resources/languages.json, updating plugin.json and updating HTML tags to read "bfString" from the SDK Language Settings
- Update the init method to load the correct language strings
- **Maintain compatibility with the existing plugin functionality**

#### Plugins Lnaguage Structure
| plugin              | language tag                | language JSON structure                                                                    |
| ------------------- | --------------------------- | ------------------------------------------------------------------------------------------ |
| MCM                 | `bfLanguageSettings_en-us`  | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` |
| Event               | `$bfLanguageSettings_en-US` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` |
| document manager    | `$bfLanguageSettings_en-us` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` |
| secure file manager | `$bfLanguageSettings_en-us` | `{secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}` |

- Target JSON Structure: `{sections: {secctionName: {labels: {labelName: { title: "title text", defaultValue: "something"}}}}}`

--- 
## Updating Files
Once the CSS and language tab have been integrated into the plugin, the HTML and Gulp files will need to be updated to read the new CSS file. This can be done by updating the file path in the HTML file and adding the new CSS file to the Gulp file's watch task. 

1. Update the HTML tags to show text strings from language bfString
2. Update the HTML files to include the new file path for the CSS file
3. Update the JS functionalities to use the language get method when needed
4. Add the new CSS file to the Gulp file's watch task to ensure changes are detected and compiled

## Testing
Testing should be done to ensure that the plugin functions as expected after the CSS and language tab integration. This includes testing the language-switching functionality and ensuring that all text within the plugin is translated correctly. 
