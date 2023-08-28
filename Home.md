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
- for created & saved & archived segments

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
estimate-->save;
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
save-->activate
activate-->send[send to ssps]
send[send to ssps]-->redirect
```

- delete
```mermaid 
graph TD;
confirmation-->yes
confirmation-->no
yes-->delete
```

- for activated segments

```mermaid 
graph TD;
activated-->getI[get segment]
getI[get segment]-->getS[get ssps]
getS[get ssps]-->edit
getS[get ssps]-->delete
getS[get ssps]-->archive
```

- edit
```mermaid 
graph TD;
confirmation-->yes
confirmation-->no
yes-->redirect
redirect-->estimate
estimate-->edit
estimate-->delete
estimate-->cancel
```

- archive
```mermaid 
graph TD;
confirmation-->yes
confirmation-->no
yes-->archive
archive-->redirect
```

- delete
```mermaid 
graph TD;
confirmation-->yes
confirmation-->no
yes-->delete
```

- Lookalike
```mermaid 
graph TD;
hascategory[at least 1 category]-->toggle
toggle-->zeero[size set to 0]
zeero[size set to 0]-->estimate
estimate-->change[slider change]

change[slider change]-->save
change[slider change]-->edit
change[slider change]-->delete
change[slider change]-->valid[size > 400]

valid[size > 400]-->activate
edit-->zero[size set to 0]
zero[size set to 0]-->estimate
zero[size set to 0]-->edit
zero[size set to 0]-->save
zero[size set to 0]-->delete
zero[size set to 0]-->toggle
```
- Retargeting
```mermaid 
graph TD;
hascategory[at least 1 category]-->toggle
toggle-->zeero[size set to 0]
zeero[size set to 0]-->estimate
estimate-->change[slider change]

change[slider change]-->save
change[slider change]-->edit
change[slider change]-->delete
change[slider change]-->valid[size > 400]

valid[size > 400]-->activate
edit-->zero[size set to 0]
zero[size set to 0]-->estimate
zero[size set to 0]-->edit
zero[size set to 0]-->save
zero[size set to 0]-->delete
zero[size set to 0]-->toggle
```

