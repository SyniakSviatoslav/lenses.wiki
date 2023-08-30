 - create
```mermaid 
graph TD;
      credentials[enter credentials]-->login
    login-->isvalid[correct credentials]
    isvalid[correct credentials]-->authsent[authourization code is sent to email]
    login-->isinvalid[wrong credentials]
    isinvalid[wrong credetinals]-->credentials[enter credentials]
    authsent[authourization code is sent to email]-->authcode[enter authorization code]
    authsent[authourization code is sent to email]-->redirect[2fa login from email]
    authcode[enter authorization code]-->isvalidcode[valid authourization code]
    authcode[enter authorization code]-->isinvalidcode[invalid authourization code]
    isinvalidcode[invalid authourization code]-->authcode[enter authorization code]
    isinvalidcode[invalid authourization code]-->credentials[enter credentials]
    isvalidcode[valid authourization code]-->login2[2fa login]
```