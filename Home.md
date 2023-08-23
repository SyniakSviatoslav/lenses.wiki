Welcome to the lenses wiki!

%% this flowchart is built using https://mermaid.js.org/syntax/flowchart.html

flowchart TB
    A[Start] --> B[[Load Configuration]]
    B --> C{{URL contains callback=in query parameter}}
    C -- yes --> D[Complete sign-in redirect]
    D --> A
    C -- no --> E[[Perform readiness checks]]
    E -- failed ---> P[End]
    E -- passed --> G[Inject custom CSS]
    G --> H[[Render UI elements to DOM]]
    H --> I{{Check if consent is granted and user is signed in}}
    I -- no consent --> J[Unload collect script]
    I -- consent, not signed in --> L[[Queue Sign in using OOF flow]] --> K[Load collect script]
    I -- consent, signed in --> M[Fetch user segments from API and set in localStorage] --> K
    H --> N>Subscribe to IAB TCF events and wait for useractioncomplete event]
    N -. useractioncomplete .-> I
    style N fill:#f9f