Discussion thread : https://github.com/Zenika/react-workbench/issues/1

---

### Links
 - https://github.com/unindented/react-workbench
 - https://github.com/Zenika/hoc-react-datgui
 - Meta data of the component (proptypes) can be extracted with :
https://github.com/reactjs/react-docgen

---

This is the first issue that describe the purpose of this project.
Each idea should have is own issue.

### General purpose
The general purpose is to test a React component in an isolated context, without giving any configuration file.

The component to test is not modified, the project where the component is is not modified neither.

### How
The project is divided into differents layers :
 1. An AST parsing gets the component propTypes or https://github.com/kadirahq/babel-plugin-react-docgen
 2. `hoc-dat-gui` wrap the component to print a dat-gui to modify propTypes (that were get by step 1) : https://github.com/Zenika/hoc-react-datgui
 3. A react(-redux) based application is created
 4. the component to test is imported into the base application (step 3.)
 5. A webpack-dev-server is started, already configured and should handle : sass, less, jsx, all js stages
 6. An API server is started to save "test states"
