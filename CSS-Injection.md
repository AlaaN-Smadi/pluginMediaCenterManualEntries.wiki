# CSS Injection and Language Tab Integration

## 1. Plugin CSS Injection

### Overview
The goal of this project is to integrate CSS injection into plugins by merging all CSS files into one file and cleaning the code by deleting old files. This will improve the efficiency of the plugin and make it easier to maintain. 

### Functional Requirements
- Merge all CSS files into one file **"layout.css"**
- Delete old CSS files to reduce clutter
- Maintain compatibility with the existing plugin functionality
- Provide documentation on how to update and maintain the CSS file

### Technical Requirements
- Use a **Gulp build** tool to merge and minify CSS files
- Ensure that the new CSS file is loaded in the correct order for the plugin to function properly

## 2. Language Tab Integration

### Overview
The goal of this project is to integrate a language tab into plugins by using SDK methods and bf.string, then update init method. This will allow users to change widget text in the plugin interface. 

### Functional Requirements
- Implement a language tab within the plugin interface
- Use SDK methods to enable language functionalities
- Ensure that all text within the plugin can be changed
- **Maintain compatibility with the existing plugin functionality**

### Technical Requirements
- Utilize SDK methods and bf.string to enable language switching
- Update the init method to load the correct language strings
- Ensure that all text within the plugin is existing in the json file

--- 
## Updating HTML and Gulp Files
Once the CSS and language tab have been integrated into the plugin, the HTML and Gulp files will need to be updated to read the new CSS file. This can be done by updating the file path in the HTML file and adding the new CSS file to the Gulp file's watch task. 

### Technical Requirements
- Update the HTML tags to read text strings from language bfString
- Update the JS functionalities to use language get method when needed
- Update the HTML files to include the new file path for the CSS file
- Add the new CSS file to the Gulp file's watch task to ensure changes are detected and compiled

## Testing
Testing should be done to ensure that the plugin functions as expected after the CSS and language tab integration. This includes testing the language switching functionality and ensuring that all text within the plugin is translated correctly. 
