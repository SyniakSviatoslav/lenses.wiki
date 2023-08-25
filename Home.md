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
    create-->redirect;
redirect-->estimate;
```
- edit
```mermaid 
graph TD;
    estimate-->valid[size > 400];
estimate-->invalid[size < 400];
valid[size > 400]-->edit;
valid[size > 400]-->save;
valid[size > 400]-->delete;
valid[size > 400]-->activate;

invalid[size < 400]-->edit;
invalid[size < 400]-->save;
invalid[size < 400]-->delete;
```

- save
```mermaid 
graph TD;
    save-->estimate;
estimate-->saved;
```

- activate
```mermaid 
graph TD;
    estimate-->valid[size > 400];
 estimate-->invalid[size < 400];
valid[size > 400]-->confirmation;
invalid[size < 400]-->edit;
confirmation-->yes
confirmation-->no
yes-->save
save-->saved
saved-->activate
activate-->send[send to ssps]
send[send to ssps]-->redirect
no-->edit
```

- delete
```mermaid 
graph TD;
delete-->confirmation
confirmation-->yes
confirmation-->no
yes-->delete
no-->edit
```