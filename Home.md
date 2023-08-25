# Welcome to the Project Wiki!

This wiki provides documentation and information about our project. Whether you're a user or a contributor, you'll find valuable information here.

## Table of Contents

- [Home](Home)
- [Getting Started](Getting-Started)
- [Installation](Installation)
- [Usage](Usage)
- [Contributing](Contributing)
- [API Documentation](API-Documentation)

- create
```mermaid 
graph TD;
    create-->created;
created-->estimate;
```
- edit
```mermaid 
graph TD;
    estimate-->valid[size > 400];
estimate-->invalid[size < 400];
estimate-->edit;
```