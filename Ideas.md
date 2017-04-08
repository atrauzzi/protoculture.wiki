Lots of generics!

  - App will integrate `wtfnode` and a heartbeat to assist with determining when server-side processes run long
  - Redux, always
  - Base data structure for state. 
    - `platform` (`console`, `azure`, `gcloud`, `electron`, `null`)
    - `runtime` (`nodejs`, `browser`)
    - `environment`
    - `configuration`
    - `data`
  - Keyed reducer plugins
 - Environment variables, suite-level load.
 - A federate-able event bus that is invoked via and publishes received events via `redux`
   - Targets/listens to
     - Local/`window`/`postMessage`
     - Listeners
     - Message queues and other socket-y kinda things
     - Other iframes