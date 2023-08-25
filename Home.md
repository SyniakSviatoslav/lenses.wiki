# Welcome to the Project Wiki!

This wiki provides documentation and information about our project. Whether you're a user or a contributor, you'll find valuable information here.

## Table of Contents

- [Home](Home)
- [Getting Started](Getting-Started)
- [Installation](Installation)
- [Usage](Usage)
- [Contributing](Contributing)
- [API Documentation](API-Documentation)

```mermaid 
graph TD;
    Targeting page-->Create;
Create-->api/v2/segment POST;
api/v2/segment POST-->targeting segment is created with type 'core' and status 'created';
targeting segment is created with type 'core' and status 'created';-->user is redirected to segment edit page;
user is redirected to segment edit page;-->api/v2/segment/estimate is called to estimate segment's size;
api/v2/segment/estimate is called to estimate segment's size;-->segment can be edited;
```